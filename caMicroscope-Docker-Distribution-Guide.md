# Goal of this guide

The goal of this guide is to be able to install all of caMicroscope componenets using docker containers. This guide will also guide you how to upload an image, its markups and see them in caMicroscope viewer. 

# Architecture
![camicroscope architecture](https://wiki.nci.nih.gov/download/attachments/325550279/caMicroscope-Architecture.png?version=1&modificationDate=1468862245000&api=v2)

# Requirements
Please make sure you have `docker` and `git` installed.

# Building container images
## Clone all docker images
* `git clone https://github.com/camicroscope/DataDockerContainer`
* `git clone https://github.com/camicroscope/LoaderDockerContainer`
* `git clone https://github.com/camicroscope/ViewerDockerContainer`

## Build the docker images
* `docker build -t camicroscope_data DataDockerContainer`
* `docker build -t camicroscope_loader LoaderDockerContainer`
* `docker build -t camicroscope_viewer ViewerDockerContainer`

# Running docker containers


