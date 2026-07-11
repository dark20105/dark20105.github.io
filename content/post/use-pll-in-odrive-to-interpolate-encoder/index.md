---
title: "[ODrive]基于 PLL 的编码器滤波算法与插值处理"
description: 
date: 2026-07-12T01:05:04+08:00
image: 

categories:
    - ODrive
    - Encoder
    - Filter
tags:
    - ODrive
    - Encoder
    - Filter

slug: 599d9c06938e4d5abfc090256ca458db

math: true
comments: false
draft: false

weight: 1       # You can add weight to some posts to override the default sorting (date descending)

build:
    list: always    # Change to "never" to hide the page from the list
---

## 概述
本文参考资料：
- Rotor Encoder PLL and Velocity: https://discourse.odriverobotics.com/t/rotor-encoder-pll-and-velocity/224/9
- 量化 & 量化噪声： https://zhuanlan.zhihu.com/p/1937528234137875880
- PLL基本原理：https://zhuanlan.zhihu.com/p/2031694887192672228

这片文章主要参考[Rotor Encoder PLL and Velocity](https://discourse.odriverobotics.com/t/rotor-encoder-pll-and-velocity/224/9)（说是该文章的简单翻译也不为过），是 ODrive 论坛关于PLL应用在编码器上的讨论，根据 ODrive 作者的说明，PLL在这里最大的作用其实是**使用 PLL 对离散的编码器信号进行插补，滤除编码器的量化噪声**。
> So given these two states of position and velocity, the simplest thing we can do is use the velocity to predict the position over time. This is important for interpolating the encoder position between discrete counts.

## 基于 PLL 的编码器滤波

ODrive 中使用 PLL 对电机速度和位置进行观测，滤除编码器采样过程中的量化噪声，其 **PLL 运算时使用的位置单位为编码器计数值(count)，速度单位为计数变化率(count/s)**。

将速度$\omega$和位置$\theta$作为编码器的两个状态参数，进行位置观测的核心思想如下：
1. 速度为定值或速度变化及其微小时，可以通过对速度进行一阶积分，获取任意时刻（两次编码器位置更新间隔之间）的位置信息：位置预测
$$\hat{\theta}_{[k]} = \hat{\theta}_{[k-1]} + \omega_{[k-1]} * \Delta T$$
2. 通过对比采样时刻的编码器数值和预测数值，可以知道当前的估测速度与实际速度是否存在偏差：鉴相器（phase detector）
$$\Delta \theta_{[k]} = \theta_{[k]} - floor(\hat{\theta}_{[k]})$$
3. 当鉴相器输出表示存在偏差时，可以通过偏差对系统进行校正：PI 控制器
$$\omega_{[k+1]} = \omega_{[k]} + K_p * \Delta \theta + K_i * \Delta \theta *  \Delta T$$

ODrive 中核心代码只有四行：
```cpp
// Predict current pos
rotor->pll_pos += CURRENT_MEAS_PERIOD * rotor->pll_vel;

// discrete phase detector
float delta_pos = (float)(rotor->encoder_state - (int32_t)floorf(rotor->pll_pos));

// pll feedback
rotor->pll_pos += CURRENT_MEAS_PERIOD * rotor->pll_kp * delta_pos;
rotor->pll_vel += CURRENT_MEAS_PERIOD * rotor->pll_ki * delta_pos;
```

其中鉴相器部分（第二行）代码中使用了函数 `floorf(rotor->pll_pos)`，这是因为预测得到的位置 `rotor->pll_pos` 为连续的小数，而编码器实际采样数值`rotor->encoder_state`为整数，需要引入 `floor` 对 `rotor->pll_pos` 进行取整处理，将角度预测值映射到阶梯形状。
> Okay, now we do the part where we check if the encoder edge is early or late. This revolves around a function that takes the predicted angle in full float precision (so like encoder counts with many decimal places), and tells us what encoder count that should correspond to. So like, if the underlying angle is a ramp, the encoder counts will be a staircase. We use the floor function to do this ramp-to-staircase mapping.

知道当前预测值超前还是滞后，就可以通过控制器对输出进行校正（代码第三、四行）。第四行代码中以与位置偏差成比例的加速度对速度进行控制，类似一个弹簧-质量系统——但是不带阻尼的弹簧质量系统会形成一个谐振子，在正确值附近来回震荡，所以需要加入阻尼来抑制震荡。第三行中的代码将位置估计也向编码器采样值靠近一点，形成阻尼效果。
代码对应的框图如下：
![代码对应框图](3b945492ed9b4435863f723ac90ef7b3.png)

上图中位置和速度部分的代码中都有一个积分器，如果提取出来，视为 PLL 结构中的 VCO，那么ODrive 中锁相环框图如图所示：
![ODrive PLL in Encoder](ad94762b46094c2bbedae1f9803d2bf9.png)

## 参数计算

需要计算的参数只有 $K_p$ 和 $K_i$，方便起见，这里按照龙伯格观测器进行计算。

选取观测位置$\hat{\theta}$和观测速度$\dot{\hat{\theta}}$作为系统状态，得到：
$$
\begin{align}
\dot{\hat{x}} &= A \hat{x} + B u + L(y-\hat{y}) \\
\hat{y} &= C \\
\hat{x} &= \begin{pmatrix} \hat{\theta} \\ \dot{\hat{\theta}} \end{pmatrix} 
\end{align}
$$

可得：
$$
\begin{align}
\dot{\hat{x}} &= \begin{pmatrix} \dot{\hat{\theta}} \\ \ddot{\hat{\theta}} \end{pmatrix}
= \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \hat{x} + \begin{pmatrix} 0 \\ 0 \end{pmatrix} u + \begin{pmatrix} K_p \\ K_i \end{pmatrix}(y - \hat{y}) \\
\hat{y} &= \begin{pmatrix} 1 & 0 \end{pmatrix} \hat{x}
\end{align}
$$

最后可得：
$$
\begin{align}
A-LC = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} - \begin{pmatrix} K_p \\ K_i \end{pmatrix} \begin{pmatrix} 1 & 0 \end{pmatrix} = \begin{pmatrix} -Kp & 1 \\ -Ki & 0 \end{pmatrix}
\end{align}
$$

计算过程中，要求：
1. 解出来的极点可以直接作为控制器频率
2. 没有超调（极点无虚部）

则可以得到：
$$
K_p = -2 z_p \\
K_i = \frac{K_p^2}{4}
$$
其中 $z_p$为系统极点。

ODrive 中的代码也按上面的要求实现：
```cpp
motor->rotor.pll_kp = 2.0f * rotor_pll_bandwidth;
// Critically damped
motor->rotor.pll_ki = 0.25f * (motor->rotor.pll_kp * motor->rotor.pll_kp);
```

### TODO

ODrive 论坛中最后还留了一个增加电流（转矩）来预测速度的问题：
![b8901e8109d06959b7be06a355bcb7ea.png](b8901e8109d06959b7be06a355bcb7ea.png)

这个等后面有时间再看看。

## 编码器插值

编码器插值包含两部分内容：
1. 编码器数值校正；
2. 电机停止时，需要防止编码器数值随机漂移；
3. 正常运行时，使用 PLL 估计的速度进行位置插值。

ODrive 中编码器插值部分代码如下，比较简单，就不做过多介绍了：
```cpp
// 编码器数值校正
int32_t corrected_enc = count_in_cpr_ - config_.phase_offset;

if (snap_to_zero_vel || !config_.enable_phase_interpolation) {
	// 电机停止时，需要防止编码器数值随机漂移
	interpolation_ = 0.5f;
// reset interpolation if encoder edge comes
// TODO: This isn't correct. At high velocities the first phase in this count may very well not be at the edge.
} else if (delta_enc > 0) {
	// 电机停止时，需要防止编码器数值随机漂移
	interpolation_ = 0.0f;
} else if (delta_enc < 0) {
	// 电机停止时，需要防止编码器数值随机漂移
	interpolation_ = 1.0f; 
} else {
	// 	正常运行时，使用 PLL 估计的速度进行位置插值
	// Interpolate (predict) between encoder counts using vel_estimate,
	interpolation_ += current_meas_period * vel_estimate_counts_;
	// don't allow interpolation indicated position outside of [enc, enc+1)
	if (interpolation_ > 1.0f) interpolation_ = 1.0f;
	if (interpolation_ < 0.0f) interpolation_ = 0.0f;
}
float interpolated_enc = corrected_enc + interpolation_;

//// compute electrical phase
//TODO avoid recomputing elec_rad_per_enc every time
float elec_rad_per_enc = axis_->motor_.config_.pole_pairs * 2 * M_PI * (1.0f / (float)(config_.cpr));
float ph = elec_rad_per_enc * (interpolated_enc - config_.phase_offset_float);

if (is_ready_) {
	phase_ = wrap_pm_pi(ph) * config_.direction;
	phase_vel_ = (2*M_PI) * *vel_estimate_.present() * axis_->motor_.config_.pole_pairs * config_.direction;
}
```
