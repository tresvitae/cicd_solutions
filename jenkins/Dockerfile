FROM jenkins/jenkins:lts

# Skip setup wizard for easier local use (optional)
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false"

# Expose Jenkins web interface and agent ports
EXPOSE 8080 50000

# Use /var/jenkins_home as the default data directory
VOLUME /var/jenkins_home

# Jenkins runs as user jenkins by default