# Short Name

Building a simple web gallery application

# Short Description

Short description of the code pattern

# Offering Type

Cloud

# Introduction

Two sentence introduction

# Author

By Author A and Author B

# Code

* https://github.com/IBM/cos-web-gallery

# Demo

* link to demo video

# Video

* link to youtube video

# Overview

Two to three sentences about what the code pattern does and uses.

When the reader has completed this code pattern, they will understand how to:

* goal 1
* goal 2

# Flow

![](https://github.com/IBM/cos-web-gallery/doc/source/images/architecture.png)

1. From the Image Upload form the user selects an image by using the photo gallery upload form and clicks Upload.
2. The form performs a POST to the app, and the app uses the S3 SDK to generate a PUT to the IBM COS server.
3. The user clicks the Gallery tab, which makes a GET request to the app for the gallery view.
4. The app performs a GET request through the S3 SDK to retrieve the image URLs of the images that are stored in the IBM COS bucket. The image URLs passed back in the response are merged with the view template which is rendered for the user and the images are displayed.


# Included components

* [Cloud Foundry](http://cloudfoundry.org/): Build, deploy, and run applications on an open source cloud platform.
* [Cloud Object Storage](https://console.bluemix.net/catalog/services/object-storage): Build and deliver cost effective apps and services with high reliability and fast speed to market in an unstructured cloud data store.

# Featured technologies

* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.
* [Node.js](https://nodejs.org/): An open-source JavaScript run-time environment for executing server-side JavaScript code.

# Blog

## Blog Title

## Blog Author

## Blog Content

# Links

* [title](link): description
