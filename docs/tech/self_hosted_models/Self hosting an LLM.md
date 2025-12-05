Large language models are powerful tools, but most people only access them through corporate platforms. I wanted to see what it would take to run one myself. Read on to find out how I set up an LLM to run on my homeserver and how you can do it too!

# The Plan

I wanted to host my own LLM and harness the power of gen AI without all the targeted advertising and profiling that comes hand in hand with using any of the popular services. I wanted to use an open source model and host it on my own homeserver so I can be sure none of my data pertaining to the model usage finds its way into the hands of megacorporations which I understand might make me sound paranoid.  But there is evidence of algorithmic pricing and the harm it does to the consumers ([read more here](https://www.hbs.edu/ris/Publication%2520Files/22-050_ec28aaca-2b94-477f-84e6-e8b58428ba43.pdf)). But in a nutshell, companies can look at your purchasing habits and lifestyle choices to dynamically set a price for you in order to maximize their own profits. The price you pay for something might not be the same everyone else paid for it. This just does not sit right with me and some lawmakers in New York think the same too ([read more here](https://www.forbes.com/sites/anishasircar/2025/12/03/new-yorks-algorithmic-pricing-law-what-it-does-and-why-it-matters/)). 

# The Reason

To reiterate, I am not against advertising or doing market research to set a fair price for the commodities or services one offers, but dynamic pricing is not fair. Not everyone can afford to dynamically set their prices, which gives an unfair advantage to make more profits to the people who can. Rendering the playing field uneven. Not to mention the privacy nightmare the whole practice is. No one else should be interested in everything you buy, where from and for how much. The algorithms do not have feelings and will not have mercy on you when you're desperate. If the algorithm learns that someone will go to any lengths to get their hands on a life saving drug for a loved one, the algorithm will still take the decision to maximize the profits of the seller. 

Besides, undertaking this project will give anyone a deeper understanding on how these things work, to the extent the technology allows, as LLMs are essentially black boxes that do not really expose their inner workings. The only thing one can see or interfere with are the weights and that any changes there can just make the model dumb and garble all information and spit out garbage. 

# The Process

Thanks to the Open Source Community, deploying your own LLM is quite straightforward, all you need is some compute power. For the lighter models, even modest machines are enough. Models like Gemma can run without a GPU and only a couple of GBs of RAM. 

In this guide, we will go over the process of setting one up on an Ubuntu based machine, the steps will not be much different for other platforms as we will be deploying in a Docker container and dealing with Docker is more or less the same for every platform. Which brings us to the first prerequisite, [get Docker](https://www.docker.com/products/docker-desktop/).

## Make a Dockerfile

Next we will make a Dockerfile from which a Docker image will be built. Make a directory for your project and make a file called ```Dockerfile``` in it (yes, no extension!). Copy and paste the following in it:
```Dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://ollama.com/install.sh | sh

ENV OLLAMA_HOST=0.0.0.0:11434

EXPOSE 11434

CMD ["ollama", "serve"]

``` 

##### What does the code do?   

- It lays out the instructions for an image to be built, the image is based on ```ubuntu:22.04```, it then installs all the dependencies in the next line.  
- Then we install Ollama which provides the runtime for LLMs, think of Ollama as pip for python or npm for JavaScript.   
- The next line sets an environment variable to tell Ollama to listen to requests coming from any device on port 11434. The default is localhost:11434 so Ollama will not accept requests from other devices. If you are deploying it on the same device where you will be using it, it is safe to skip this line. I will be deploying it on my homeserver so I need to tell it to listen from all my other devices.   
- The next line opens port 11434 of the container so you can bind it to a port on your host machine.   
- The last line is the entry point of the conatiner, it runs Ollama inside the container, without it, the container will still have Ollama inside it but it won't be running.   

## Build the image

Run the following command:

```bash
docker build -t ollama-server .
```

This command builds the image from a Dockerfile inside the current directory and name it ```ollama-server```. This will take a solid minute or two, depending on your machine and the internet speed. 

## Make the container and run it 

Once the image is built, you can verify it by running ```docker images```. ```ollama-server``` should be at the top of the list.

Next we will start a container from this image. Run this command:

```bash
docker run -d --name ollama \
-p 11434:11434 \
-v ./ollama:/root/.ollama \
ollama-server
```

##### What does the code do?   

- Runs a container called ```ollama``` in the background, so once the container is up and running, you get back to your shell.  
- Binds the port 11434(on the left) of your host machine to the port 11434(on the right) of the container (remember this is the port we exposed in Dockerfile).   
- Mounts a directory called ollama in the present directory to ```/root/.ollama``` inside the container. This makes it so whatever is placed in the directory on the left just automatically is available in the directory on the right, which is inside the container. We mounted this so the pulled models are persistent between re-runs.   
- The container is built based on the image called ```ollama-server```.   

The LLM should now be running on your machine and listening on port 11434 from any device. You can now connect it to any front-end. If your machine is powerful enough, you can run qwen-3 Coder on it and use it for vibe coding using the Continue extension on VS Code for free without any limits!

My homeserver is a pretty old machine without a GPU and only 4 GB RAM and a 2 core CPU, but it is still enough to run ```gemma:2b``` so that is what I will do in the next step, you can look at [Ollama's models page](https://ollama.com/search) and select the model you want to run.

## Quick demo

You can give prompts to the model from anywhere by sending a post request to the ```/api/generate``` endpoint exposed by Ollama. I will show a quick demo using curl from my PC, sending requests to my homeserver with curl. 

![alt text](image.png)

This also works from the localhost as well, see below: 

![alt text](image-1.png)

## ⚠️ Security Considerations

> Exposing your machine to unrestricted access as shown above is not recommended as it comes with serious security risks. Be sure to set your firewall in a way that only your devices are allowed to connect to your model. I recommend reading [this](https://www.configserverfirewall.com/ufw-ubuntu-firewall/ufw-allow-port/) for more detail. Properly setting up your firewall and then setting manual IP addresses on your router for your devices will get you most of the way there, but will work only as long as you are connected to your router, i.e. the same subnet. You can use services like [Tailscale](https://tailscale.com/) for accessing your models from anywhere. 

## Pull your selected model

Run the following code:
```bash
docker exec -it ollama bash
```
to start a bash shell in the container and then run 

```bash
ollama pull gemma:2b
```
This will download gemma:2b and will be ready to use. Then you can ```exit``` from inside the container. 

Or, you can do this with just one command 

```bash
docker exec -it ollama ollama pull gemma:2b
```

# Things to keep in mind

- Set the environment variable ```OLLAMA_HOST``` based on your use case.
- Always check the system requirements for the models you want to run
- Be careful of bad actors when you have exposed your machine to the internet without any restrictions. Use a VPN like tailscale. 

# Conclusions and future plans

Running your own LLMs locally is straightforward and very uncomplicated thanks to the work of the Open Source Community. 

Something I have in mind for this project is to personalize the model by storing my data in a vector database. I can connect all my notes to this model and have natural language search on them. This approach can be very useful for companies to store internal documents and let anyone access the knowledge base in natural language. 