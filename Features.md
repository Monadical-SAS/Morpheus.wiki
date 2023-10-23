Morpheus allows you to use its interface to generate and customize your art creations using AI models for image generation. It will allow you not only to think and write what you imagine but also to generate images from your sketches and edit them. If you not only want to use your vision and imagination but also want to be able to share it with someone else, Morpheus offers a collaborative tool for drawing sketches.  

Being Morpheus an open-source project, we try to use as many open-source tools as possible. That's why we make use of the HuggingFace libraries and its repository of models, built by the community. We have also integrated Excalidraw into Morpheus to provide you with a collaborative environment.

Let's look at each of these features in more detail below.

## AI models by default
Morpheus uses the HuggingFace libraries and models and by default has integrated the use of the following image generation models:

 - Stable Diffusion XL. With this model, you can create/transform images using text to image(text2img), image to image (img2img), and inpainting. By default the [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) model is used.
 - Stable Diffusion V2. With this model, you can create/transform images using text2img, and img2img. By default, the [stabilityai/stable-diffusion-2](https://huggingface.co/stabilityai/stable-diffusion-2) model is used.
 - Stable Difussion V1.5. With this model, you can create/transform images using text2img, and img2img. By default the [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5) model is used.
 - Openjourney model is used by default. With this template, you can create/transform images using text2img, and img2img. By default, the [prompthero/openjourney](https://huggingface.co/prompthero/openjourney) model is used.
 - Pix2Pix. This model allows you to transform one image into another. By default, the [timbrooks/instruct-pix2pix](timbrooks/instruct-pix2pix) model is used.
 - Stable Diffusion Inpainting. By default, the [runwayml/stable-diffusion-inpainting](https://huggingface.co/runwayml/stable-diffusion-inpainting) model is used 
- Stable Diffusion Upscaling-4x. This model allows a 4x upscaling to a base image. By default, the [stabilityai/stable-diffusion-x4-upscale](https://huggingface.co/stabilityai/stable-diffusion-x4-upscaler) model is used.

However, you can add more models using the Morpheus Admin system.



## Authentication system
A full authentication system based on auth2, allows a user to authenticate with email and password, and log in with Google, It is easy to extend to allow other mechanisms such as Facebook, Twitter, Apple, etc. It also allows password recovery. 

<center>
<img src="https://github.com/Monadical-SAS/Morpheus/assets/1589267/eb733fe6-929e-4056-949b-559a19ca3426" width="50%" />
<img src="https://github.com/Monadical-SAS/Morpheus/assets/1589267/e07f8ff3-7672-4f9a-bf19-ccc37a6e4fc3" width="50%" />
<img src="https://github.com/Monadical-SAS/Morpheus/assets/1589267/09058238-5c50-459e-a33e-0637e44dcfd9" width="50%" />
</center>

## Admin system
It is WebUI that allows you to manage all related models used in Morpheus. It allows you to register, edit, disable, and remove a Generative AI model. It also has an authentication system where only authorized users can log in.

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/afc7ac9a-c5a8-4345-acc5-c471761904e9)
![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/89260579-ffa7-4495-857d-6296fce8a5e5)



## Generation of images based on a prompt
The user enters as text a description of the image he wants to generate, the user can select between different AI models and play with the different settings available to adjust the output image. 

<img width="1432" src="https://github.com/Monadical-SAS/Morpheus/assets/1589267/bc8fbfa4-a6c2-4681-bb46-983d2ec70624">

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/1a167b31-a4bc-4b20-afae-90ccbd5780dd)

## Generation of images based on another image
The user loads a base image and describes the changes he wants to apply through a prompt.

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/756f73b1-2ac0-4d71-be28-430348955737)

<img width="1435" alt="CleanShot 2023-10-23 at 17 13 54@2x" src="https://github.com/Monadical-SAS/Morpheus/assets/1589267/6f31215e-4951-4c3d-9f5e-f3dc8cb50658">


PD: Results will be significantly improved when we integrate the latest SD model for img2img, inpainting, and controlnet. 

# Changing the style of an image 
The user can upload an image either from his local computer, paint a new one with the painting app or reuse a previous generation from the gallery, after uploading the image the user can change the style of any image based on an entered prompt, the user can choose between different styles such as Impressionism, Surrealism, Pop Art, Minimalism, Abstract Art, Paintings, etc. or also choose the style of a  specific artist. [https://stable-diffusion-art.com/illustrated-guide/](https://stable-diffusion-art.com/illustrated-guide/) 

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/774c2ccd-e505-462d-9b87-c1fe1a7cbd0b)


## Integrated collaborative painting system 
The user can make initial sketches of the desired resulting image in an online editor, the user can also collaborate with other users to create a collaborative painting. The painting tool can be easily extended or replaced by another as needed.

Coming soon: Load an image generated by an AI model into the online editor to make the required modifications.

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/aa0da7da-03d3-462f-94ba-c17a7c3df1c8)

## Modify sections of existing images 
The user can select a part of the image to be replaced and through a prompt specify to an AI model the changes to be made.

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/87d2e1bc-51d9-41b5-9673-9b6bba014778)

## Image gallery
Allows users to store in a private folder their favorite images, the user can also create image collections to store similar concepts. The images and concepts in the gallery can be used as base images to be edited with AI models.

Coming soon: create a public collection that allows users to share their favorite images with the rest of the world, users can also use any of the public images as a base for new generation. 
Coming soon: allow users to share their collections with other users. 

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/fabdf9de-3f09-4497-967d-84c63f8e426e)

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/d416aa7c-bc9a-4e22-82fa-df003d9fedff)

## Model serving engine 
The system serving artificial intelligence models is built on top of https://www.ray.io/  which has become standard for deploying Python applications and artificial intelligence models that can scale easily and quickly. 

### Portability 
Morpheus was built to cover different scenarios, from the developer who wants to run the project on his local PC to the company that wants to deploy the complete system in the cloud. Just a couple of commands are all it takes to have an application ready to go into production. Morpheus also runs on a Kubernetes cluster, which makes it a platform-agnostic system that can be easily switched between platforms.

### Scalability
Morpheus has an automatic horizontal scaling system, which allows the system to provision or de-provision new resources as the demand for services increases or decreases due to the number of users. The minimum and maximum amount of resources to be used can be configured using global variables in the project configuration files.
Morpheus also makes use of the warm pool strategy that allows to quickly run new server instances if required.

### Stack
A system built with modern technologies such as NextJs for the front end, fast API for the backend, PostgreSQL as the database, and global architecture based on a plug-in system made using microservices and micro frontends. Modular software that is easy to scale and extend. Morpheus has infrastructure as code that allows it to easily deploy, update, and disassemble the entire system.


















