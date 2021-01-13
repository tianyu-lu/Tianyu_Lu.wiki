Jan. 12, 2021  
Time: 1 hr  
Objective: Install docker and run the BCB420 container. Start R studio in this container.  

## Installation

Completed with no issues.

## Setup BCB420 Image

Run 

```docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021```

Running R Studio successful.

![](https://imgur.com/myPhMC2)