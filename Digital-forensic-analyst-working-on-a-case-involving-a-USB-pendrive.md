## Imagine you're a digital forensic analyst working on a case involving a USB pendrive suspected to contain crucial evidence. Detail the steps you would take to acquire the evidence and recover files from the pendrive using the following tools: Guymager for creating a dd file, and Foremost for file recovery. Explain each step of the process, from connecting the pendrive to your forensic workstation to generating a dd file using Guymager, and then recovering files using foremost. 


Deleting the Cilian.png image from this usb. 

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/d247a378-c9a2-48da-a7d9-3f69c242c621)

 
![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/d65e8cfc-5bf2-4a5f-9c8c-19e6bb0d8431)

 Creating a disk image using Guymager. 

### Guymager for creating a dd file

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/1a6b8e2f-c875-4623-b40d-a0004d735d69)


![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/dd59175d-cb4d-465f-aeb7-d7154dc87f5b)


Right click and select "Acquire Image" and set the required options

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/aa8c1543-7183-4075-9beb-6fcac5df4bfa)


Click start to get the process to be started

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/00affd41-cfff-413f-8c97-b70158eed82d)


After completion we'll be able to view the case.dd file in the defined path

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/73410e28-bf6a-44ef-a42e-5733b59d71ad)


Now we'll be using **foremost** to recover the image from case.dd file

To recover the jpg image from from the dd image file, use the following command syntax:

`foremost -t png -i <input_file> -o <output_directory>`

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/0dad4182-66e9-4cf0-bbe2-b4492f1c368f)


After successful completion, go to the defined path to check the file is recovered

![image](https://github.com/Deekshith19/Forensics_Lab/assets/56424454/08f1a6e6-489f-4503-8ea4-ce87944def21)

Yes the file **Cilian.png** got recovered with another name **00018552.png**