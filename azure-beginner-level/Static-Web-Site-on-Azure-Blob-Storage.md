# Deploy a Static Website with Azure Blob Storage###

## 1. Goal & Problem

**What I wanted to solve/test:** I wanted to learn how to host a static website on Azure without managing a web server, using Blob Storage's static website hosting feature.

**Tools used:**

Microsoft Azure subscription and Azure Portal
Azure Storage Account (Standard, LRS, StorageV2)
Microsoft Learning lab: Deploy a static website with Azure Blob Storage
A text editor for creating index.html and 404.html
A web browser for testing

## 2. Quick Steps (Execution)

**Step 1: Create the storage account and enable static website hosting**

Created the resource group rg-gp-static-website.
Created a Standard LRS storage account with a globally unique name.
Enabled Static website under Data management, with index.html as the index document and 404.html as the error document.
Noted the Primary endpoint URL (https://<account>.z13.web.core.windows.net/).

**Step 2: Upload and verify the site content ***

Created a simple index.html (Version 1 - Landing Page) and a custom 404.html (Page Not Found).
Uploaded both files to the $web container.
Opened the Primary endpoint to confirm the landing page loaded.
Visited a made-up path (e.g. /fakepage) to confirm the custom 404 page appeared, and that its home link returned to the landing page.

## 3. Outcome

**Final Result:** A working static website served from Azure Blob Storage at the Primary endpoint, with a custom landing page and a custom 404 page.
Screenshots: [add $web container with files], [add Static website page showing Enabled + endpoint], [add landing page], [add custom 404 page]

**Did it work?** Yes. I didn't hit any errors or blockers. The site loaded correctly and the custom 404 page worked as expected.

## 4. Key Learning

**Main Takeaway:** Azure Blob Storage can host a static website cheaply with no web server, and keeping everything in one resource group keeps the setup organized.
