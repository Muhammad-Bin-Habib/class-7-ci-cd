# Class 7 – CI/CD Assignment

## Jenkins Freestyle Job

### Objective
Set up Jenkins on an AWS EC2 Ubuntu instance and create a Freestyle Job to execute basic shell commands.

### Tools & Technologies
- AWS EC2
- Ubuntu 26.04 LTS
- Jenkins 2.580.3
- OpenJDK 21
- Linux Shell (Bash)

### Tasks Completed

1. Launched and configured an AWS EC2 instance.
2. Installed Java OpenJDK 21.
3. Installed and started Jenkins.
4. Accessed the Jenkins web interface through port 8080.
5. Created a Freestyle Job named `sample_freestyle`.
6. Configured the job to execute shell commands.
7. Triggered a manual build.
8. Verified successful execution through Jenkins Console Output.

### Build Commands

```bash
echo "Hello from Jenkins"
date
whoami
```

### Build Output

```text
Hello from Jenkins
Wed Dec 9 15:54:05 UTC 2026
jenkins
Finished: SUCCESS
```

### Result

The Jenkins Freestyle Job executed successfully. The console output confirmed that all configured shell commands ran without errors
