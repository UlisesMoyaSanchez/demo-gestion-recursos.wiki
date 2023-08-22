## Introduction
_Label Studio_ is an open source data labeling tool that supports multiple projects, users and data types in one platform.

To see more information and documentation about _Label Studio_, enter the following link: [Label Studio](https://labelstud.io/guide/get_started.html#Quick-start)


## Install
Follow the next steps to install [Label Studio](https://labelstud.io/guide/get_started.html#Quick-start):

1. Install Label Studio using pip:
```bash
# To install on Linux:
pip install label-studio

#To install on Windows:
py -m pip install label-studio
```

## Usage
Now you can run the _Label Studio_dashboard to use it as you follow the next steps:

1. Run this command on terminal:
```bash
label-studio start
```
It should open up a web browser with the url: localhost:8080 or 8081, now you can use _Label Studio_

## Limitations
`Maximum total size of all files is 262144000 bytes) `

## Video labeling
In _Label Studio_ you can label every format to help you in the training of a model, or simply use it for a guide, for this example we are gonna label a video of an aquarium:

1. You'll need to create a project for video object detection:
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/eda839fc-acb8-4606-b92b-9e9f099f59a8)

2. Now add some video to use, for this example we can only use formats **mpeg4**, **webp** or **webm**:
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/cc2dab99-be74-401a-8335-e0e72d3e7ef2)

3. You can use the template you need, we'll use **video object tracking**:
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/d79823bb-f080-4f6e-b16c-12dda4e5447c)

4. Now you can add the labels you are gonna be working with:
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/2020e976-347a-4542-8239-d97e15c51fbf)

5. For the labeling you can go frame by frame once you imported the video that you want to label, just need to select the label that you want to use and the frame you're going to label, when you finish you need to click the button 'submit' or 'update':
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/a8618e43-6888-45e0-af38-cc9b6339080f)

6. Once you have your video labeled, you can see the json results for use, you can export it like json in the button 'export' or you can see directly the json like this:
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/853cdce0-cd7b-4e71-ab4b-34b6bdf48872)
![image](https://github.com/UlisesMoyaSanchez/demo-gestion-recursos/assets/114272729/173000ff-3b55-43e1-9e13-a49d413091b1)





 


