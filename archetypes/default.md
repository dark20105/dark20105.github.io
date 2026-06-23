---
title: "{{ replace .Name "-" " " | title }}"
description: 
date: {{ .Date }}
image: 

categories:
    # - Example Category
tags:
    # - Example Tag

slug: 

math: true
comments: false
draft: true

weight: 1       # You can add weight to some posts to override the default sorting (date descending)

build:
    list: always    # Change to "never" to hide the page from the list
---