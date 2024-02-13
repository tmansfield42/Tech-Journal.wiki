# Monica - Docker Hub 

Find Monica's image on the Docker hub [here](https://hub.docker.com/_/monica)

## Introduction
Monica is an open source personal relationship management system to organize the interactions with your loved ones.

## Prerequisites: 
Have a machine capable of pulling docker images from the web. Follow [my Docker guide](https://github.com/tmansfield42/Tech-Journal/wiki/Docker) for help.


## Guide
Edit the ```docker-compose.yml``` file and paste my edited monica [docker-compose.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/Monica-docker) file in there.

You may need to change the APP_KEY: If this is the case, use [Norton's password generator](https://my.norton.com/extspa/passwordmanager?path=pwd-gen) (or any 32-char key generator). Set the length to 32 and exclude punctuation. 

as so:

![](https://github.com/tmansfield42/Tech-Journal/blob/main/thisisimportant.png)

In this same directory, run ```docker-compose up -d``` and ```docker ps``` to check if the process has run correctly. If so, go to docker01-michael:8085 and you should see the Monica setup page. 

Follow the instructions on screen and enjoy Monica!


## Problems
- Even after generating a 32 character key I kept getting an error when I went to my webpage telling me I was using an unsupported cipher. Using the command Monica gives you to generate this key ```echo -n 'base64:'; openssl rand -base64 32``` does NOT work. Every time this command is used, the key always has punctuation which is unsupported. 

![](https://github.com/tmansfield42/Tech-Journal/blob/main/doesntowrk.png)


## Advanced GitHub Usage
- Working with GitHub API
- Customizing GitHub workflows with GitHub Actions
- Implementing GitHub Apps and webhooks
- Managing large repositories efficiently
- Exploring GitHub Enterprise for enterprise-level solutions

## Case Studies and Use Cases
- Success stories of organizations leveraging GitHub effectively
- Real-world examples of open-source projects thriving on GitHub
- Lessons learned from using GitHub in various development scenarios

## Conclusion
- Recap of key takeaways
- Encouragement to explore GitHub further
- Importance of documenting and sharing knowledge within the tech community

## References
- Links to relevant documentation
- Additional resources for learning GitHub
- Citation of any external sources used in the tech journal
