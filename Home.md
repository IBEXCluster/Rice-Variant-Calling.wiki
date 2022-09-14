# Welcome to the Rice-Variant-Calling wiki!

### Principal investigator:
 
Prof. Rod A. Wing,

Director, Center for Desert Agriculture, 

Professor, Biological and Environmental Science and Engineering,

4700 King Abdullah University of Science and Technology, Thuwal 23955-6900,

Kingdom of Saudi Arabia

### **Authors:**
Nagarajan Kathiresan {nagarajan.kathiresan@kaust.edu.sa}

Yong Zhou {yong.zhou@kaust.edu.sa}

Luis F. Rivera Serna {luis.riveraserna@kaust.edu.sa}


## Demo in Workstation or Laptop using Docker. 
**Prerequisite:**
  1. Docker installation 
  2. Download the demo rice genome dataset and pipeline scripts: 

       Download [link](https://drive.google.com/file/d/1-f_ImVQ-iVmVZOEy-gRcw6VqXBQINi09/view?usp=sharing)
  3. untar the download file: 

      `tar -xzvf rice_pipeline_demo.tar.gz`
  4. Download the docker image: 

       `sudo docker pull ibexcluster/biohpc:v1.0` 

   5. Ensure the docker image is available in your workstation/Laptop:

         `sudo docker images `

   6. Start the docker image and include the mount points (source and destinations): 

         `sudo docker run -d -it --name biohpc --mount type=bind,source="$(pwd)",target=/demo  ibexcluster/biohpc:v1.0`  
    
   7. Ensure the docker image is running at your workstation: 
           `sudo docker ps -a`
   ## Input data preparation: 
       We are providing 2 rice genome samples (ERS467814 and ERS467860). To improve the quality, each samples are resequenced two times and the summary is as follows:

***
 
      