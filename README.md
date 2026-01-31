# Coding Assignment 11 – Docker File

## Description
This project creates a Docker-based development environment for a React application.
The application displays an <h1> tag with the text Codin 1.

## Requirements
- Docker
- Node.js

## How to Run the Application

### Step 1: Build Docker Image
docker build -t kaur_harmanpreet_coding_assignment11 ./kaur_harmanpreet_site

### Step 2: Run Docker Container
docker run -p 7775:3000 --name kaur_harmanpreet_coding_assignment11 kaur_harmanpreet_coding_assignment11

### Step 3: Open in Browser
http://localhost:7775

## Container Details
- Container Name: kaur_harmanpreet_coding_assignment11
- Working Directory: kaur_harmanpreet_site
- Port: 7775
