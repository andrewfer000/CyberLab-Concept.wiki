# Building a Lab

So you are an instructor or curriculum developer and decided to give CyberLab Simulator a try. That's awesome! Thank you for building with CyberLab Simulator!

In simple terms, A "lab" is a JSON code file which is part of a "course". A course is just a directory in the courses directory of CyberLab's backend. A course is made of a labs directory and a vm_images directory. vm_images are QCOW2 virtual hard drives and ISO files you provide to your labs. The JSON files for your labs are stored in the labs directory. 

Note for vm_images is to keep them small. They need to be copied every time a student starts a lab.  
   