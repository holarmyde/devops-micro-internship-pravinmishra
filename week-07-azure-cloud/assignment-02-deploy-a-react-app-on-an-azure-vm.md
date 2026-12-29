# Assignment 2 — Deploy a React App on an Azure VM (Ubuntu + Nginx)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will provision a secure Ubuntu virtual machine in Microsoft Azure, build the `my-react-app` React application, and serve the production static build through Nginx. You will validate the deployment from the VM's public IP.

---

# Task 1 — Create a Resource Group

## Goal

Create the Azure Resource Group `react-app-rg` in a region close to you.

### Evidence

#### Screenshot 1 — Resource Group overview showing the name and region

![task 1](screenshots/Screenshot%20with%20Resource%20Group%20overview%20showing%20the%20name%20and%20region.png)

---

# Task 2 — Provision Ubuntu VM with Correct Networking

## Goal

Create an Ubuntu VM with a Network Security Group allowing SSH (22, restricted to your IP where possible) and HTTP (80).

### Evidence

#### Screenshot 2 — Azure VM overview page showing the VM name, Resource Group, and region

![task 2](screenshots/Screenshot%20with%20Azure%20VM%20overview%20page%20showin%20d%20VM%20name,%20Resource%20Grp,%20and%20region.png)

---

#### Screenshot 3 — Network Security Group inbound rules showing ports 22 and 80 allowed

![task 2](screenshots/Screenshot%20with%20Nwk%20Security%20Grp%20inbound%20rules%20showing%20ports%2022%20and%2080%20allowed.png)

---

# Task 3 — SSH into the Azure VM

## Goal

Connect to the VM over SSH and confirm the Linux prompt is visible.

### Evidence

#### Screenshot 4 — Terminal showing a successful SSH login with the prompt visible

![task 3](screenshots/Screenshot%20with%20Terminal%20showing%20a%20successful%20SSH%20login%20with%20the%20prompt%20visible.png)

---

# Task 4 — Update OS and Install Prerequisites (Git, Node.js, npm)

## Goal

Update Ubuntu and install Git, Node.js, and npm.

### Evidence

#### Screenshot 5 — Terminal output showing `node -v` and `npm -v`

![task 4](screenshots/Screenshot%20with%20Terminal%20output%20showing%20node%20-v%20and%20npm%20-v.png)

---

# Task 5 — Clone and Build the React App

## Goal

Clone `my-react-app`, install dependencies, and run `npm run build` to produce the `build/` directory.

### Evidence

#### Screenshot 6 — Terminal showing successful `npm run build` completion and `ls -la build` output

![task 5](screenshots/Screenshot%20with%20Terminal%20showing%20successful%20npm%20run%20build.png)
[task 5](screenshots/Screenshot%20with%20Terminal%20showing%20successful%20ls%20-la%20build%20output.png)

---

# Task 6 — Install and Configure Nginx to Serve the React Build

## Goal

Install Nginx and configure it to serve the `build/` directory with `try_files $uri /index.html;` for SPA routing support.

### Evidence

#### Screenshot 7 — Successful `sudo nginx -t` output

![task 6](screenshots/Screenshot%20with%20Successful%20sudo%20nginx%20-t%20output.png)

---

#### Screenshot 8 — Nginx configuration snippet showing the build root and `try_files` directive

![task 6](screenshots/Screenshot%20with%20Nginx%20configuration%20snippet%20showing%20the%20build%20root%20and%20directive.png)

---

# Task 7 — Test the Deployment (Public IP)

## Goal

Confirm the React app loads through the VM's public IP, navigation works, and a nested route still works after a page refresh.

### Evidence

#### Screenshot 9 — Browser showing the React app with the public IP visible in the address bar

![task 7](screenshots/Screenshot%20with%20Browser%20showing%20the%20React%20app%20with%20the%20public%20IP%20visible.png)

---

# Task 8 — Basic Hardening

## Goal

Restrict the SSH Network Security Group rule to your IP if not already restricted, and confirm the firewall does not block port 80.

### Evidence

#### Screenshot 10 — Network Security Group rule showing SSH restricted to your IP

![task 7](screenshots/Screenshot%20with%20Network%20Security%20Group%20rule%20showing%20SSH%20restricted%20to%20your%20IP.png)

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post sharing your experience deploying the React application on an Azure VM using Ubuntu and Nginx.

Include:

- A screenshot of the live React application showing your full name and deployment date
- Your application URL: `http://<AZURE_VM_PUBLIC_IP>`
- A caption in your own words explaining what you deployed, what you learned about Azure VMs, Network Security Groups, SSH, building React applications, and Nginx, and any challenge you resolved

Include these hashtags:

#DMIByPravinMishra #Azure #DevOps #CloudComputing

Add the credit note for your track, replace `YOUR-GITHUB-USERNAME` with your GitHub username, and include the tags specified in the assignment guidelines.

### Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

`https://lnkd.in/p/eeWZkmv3`

---

#### Screenshot 11 — Published LinkedIn post showing your caption, application URL, and live React application screenshot

![linkedIN](screenshots/Screenshot%20with%20reacct%20linkedIn%20post.png)

# Submission Instructions

- Add all required screenshots in your submission
- Do not expose SSH private keys, passwords, or Azure account information

---

# Completion Checklist

<<<<<<< HEAD
- [✅] Task 1: Resource Group created (Screenshot 1)
- [✅] Task 2: Ubuntu VM provisioned with correct NSG rules (Screenshots 2 & 3)
- [✅] Task 3: SSH access verified (Screenshot 4)
- [✅] Task 4: Git, Node.js, and npm installed (Screenshot 5)
- [✅] Task 5: React app built successfully (Screenshot 6)
- [✅] Task 6: Nginx configured with SPA routing support (Screenshots 7 & 8)
- [✅] Task 7: App verified via the VM public IP, including route refresh (Screenshot 9)
- [✅] Task 8: SSH hardening applied (Screenshot 10, optional)
- [✅] No sensitive data exposed
=======
- [✅] Task 1: Resource Group created (Screenshot 1)
- [✅] Task 2: Ubuntu VM provisioned with correct NSG rules (Screenshots 2 & 3)
- [✅] Task 3: SSH access verified (Screenshot 4)
- [✅] Task 4: Git, Node.js, and npm installed (Screenshot 5)
- [✅] Task 5: React app built successfully (Screenshot 6)
- [✅] Task 6: Nginx configured with SPA routing support (Screenshots 7 & 8)
- [✅] Task 7: App verified via the VM public IP, including route refresh (Screenshot 9)
- [✅] Task 8: SSH hardening applied (Screenshot 10)
- [✅] No sensitive data exposed
>>>>>>> upstream/main

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
