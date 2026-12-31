**Project Overview**



This project demonstrates a CI/CD workflow that retrieves application code from GitHub, builds a Docker image, pushes the image to Docker Hub, and deploys the container on a local Ubuntu machine using Jenkins.



**Tools and Technologies**



GitHub as Source Code Repository

Jenkins as CI/CD Tool

Docker for Containerization

Docker Hub as Container Registry

Ubuntu Local Machine as Deployment Server



**Project Architecture**



Developer

&#x20;   |

&#x20;   v

GitHub Repository

&#x20;   |

&#x20;   v

Jenkins Pipeline

&#x20;   |

&#x20;   +--> Build Docker Image

&#x20;   |

&#x20;   +--> Push Image to Docker Hub

&#x20;   |

&#x20;   +--> Pull Latest Image

&#x20;   |

&#x20;   +--> Deploy Container

&#x20;   |

&#x20;   v

Docker Container

&#x20;   |

&#x20;   v

Node.js Application



**Setup**



**Step 1: Install Java**



Official Site:

https://www.jenkins.io/doc/book/installing/



sudo apt update



sudo apt install openjdk-17-jdk -y



java -version



**Step 2: Install Jenkins**



curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null



echo deb \[signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null



sudo apt update



sudo apt install jenkins -y



Start Jenkins:

sudo systemctl enable jenkins

sudo systemctl start Jenkins



Verify:

sudo systemctl status Jenkins



Get Admin Password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword



Access:

http://localhost:8080



**Step 3: Install Docker**



sudo apt install docker.io -y



Start Docker:

sudo systemctl enable docker

sudo systemctl start docker



Verify:

docker --version



**Step 4: Give Jenkins Access To Docker**



sudo usermod -aG docker Jenkins



Restart Services:

sudo systemctl restart docker

sudo systemctl restart Jenkins



Verify:

groups Jenkins



Expected:

jenkins docker



**Step 5: Jenkins Plugins**



Docker Pipeline



**step 6: Add Docker Hub Credentials**



Username : Docker Hub Username

Password : Docker Hub Password / Access Token

ID       : dockerhub



**Step 7: Create Jenkins Pipeline Job**



New Item

&#x20;  |

Pipeline

&#x20;  |

NodeJS-CICD



**Step 8: Execute Pipeline**



Click:

Build Now



Pipeline Flow:



GitHub Checkout

&#x20;     |

Docker Build

&#x20;     |

Docker Login

&#x20;     |

Docker Push

&#x20;     |

Docker Pull

&#x20;     |

Deploy Container

&#x20;     |

Application Live



**Verification**



Check Running Container:

docker ps



Check Images:

docker images



Open Browser:

http://localhost:3000



Expected Output:

DevOps CI/CD Project Working





