# Morpheus admin ui
   
_WebUI to handle the model management for the Morpheus Project_
    
<br/>


Morpheus-Admin is a WebUI that allows you to manage all related models used in Morpheus. It allows you to register, edit, disable, and remove a Generative AI model. This can also be done using morpheus CLI but morpheus-admin offers a more user-friendly interface. Unlike CLI, morpheus-admin uses a Firebase authentication interface so that only admin users can administer the models.

## Architecture

*morpheus-admin* is a client running as a microservice, connected to other existing microservices in morpheus: 

![image](https://github.com/Monadical-SAS/Morpheus/assets/1589267/c13a957b-016c-4170-ac0c-89504efa96b1)

The *morpheus-admin* service uses the morpheus API to register, update or delete model information in S3 and the database. The S3 bucket is used only in production (in a Kubernetes cluster). When you run morpheus in other environment, models are stored in a local volume in path `/mnt/`

When you want to register a new model, morpheus-server checks if this model was downloaded before. The morpheus-server API downloads the models into a temporary folder specified in secrets.env. This folder is set as `tmp` by default and it can be found inside morpheus-server. 

If you are running in the production environment, the model is downloaded in the internal storage of the container/pod of morpheus-server in the same folder `tmp`. Once the model is downloaded, it is uploaded to the S3 bucket and then the model information is registered in the database. However, to clean up the pod's internal storage, the downloaded model files are deleted from the pod's disk. In other cases, the model is just downloaded and stored inside a docker volume.

## How to run it

## How to use it



### Login as admin user



### Model information

Before registering a model, it is important to note what information needs to be registered. In general we can use the information found in the README of the model on the HuggingFace page, but you can customise it.
As with the CLI, to register a model, the following information must be passed in: 

 - **Name**. This is the name of the model that appears in the morpheus interface
 - **Description**. Information about what the model does
 - **Source**. is the name under which the model is registered with HuggingFace. It is important to specify it well since this parameter is the one used to download the model from its respective repository.
 - **Kind**. It is used to specify the nature of the model. Its values can be *diffusion, controlnet, prompt*. This is because morpheus handles generative models, controlnet models and uses a magicprompt model.
 - **is_active**. To specify whether the model can be used or not
 - **url_docs**. Url with the documentation or information of the model. Usually it is the url of huggingface
 - **categories**. This is related to the functionalities of a model. They can be *text2img, img2img, pix2pix, inpainting, upscaling, processing, controlnet*.
 - **extra_params**. This field is used to add additional information about a model. It is used in particular for controlnet models, in order to specify their functionality.

For example:

```yaml
name: "Stable Diffusion XL"
description: "SDXL 1.0: A Leap Forward in AI Image Generation"
source: "stabilityai/stable-diffusion-xl-base-1.0"
kind: "diffusion"
is_active: true
url_docs: "https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0"
categories:
  - name: "text2img"
  - name: "img2img"
  - name: "inpainting"
   
name: "Stable Diffusion v1.5"
description: "Stable Diffusion is a latent text-to-image diffusion model capable of generating photo-realistic images given any text input. he Stable-Diffusion-v1-5 checkpoint was initialized with the weights of the Stable-Diffusion-v1-2 checkpoint and subsequently fine-tuned on 595k steps at resolution 512x512 on 'laion-aesthetics v2 5+' and 10% dropping of the text-conditioning to improve classifier-free guidance sampling."
source: "runwayml/stable-diffusion-v1-5"
kind: "diffusion"
is_active: true
url_docs: "https://huggingface.co/runwayml/stable-diffusion-v1-5"
categories:
  - name: "text2img"
  - name: "img2img"
  - name: "controlnet"

name: "Canny edges"
description: "ControlNet is a neural network structure to control diffusion models by adding extra conditions. This checkpoint corresponds to the ControlNet conditioned on Canny edges."
source: "lllyasviel/sd-controlnet-canny"
kind: "controlnet"
is_active: true
url_docs: "https://huggingface.co/lllyasviel/sd-controlnet-canny"
categories:
  - name: "controlnet"
  - name: "processing"
extra_params:
  type: "canny"


```

### Register a model

By default, when morpheus runs for the first time, it registers the metadata of some default models in a database. Therefore, you will see a table populated with some models. 

**screenshot here**


If the model files are not downloaded, morpheus will automatically download them when they are used.

![](https://docs.monadical.com/uploads/1eaa6235-0791-46e6-a135-eba37568446c.png)

### Update a model

### Delete a model
