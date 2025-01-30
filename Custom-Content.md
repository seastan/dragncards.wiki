DragnCards is a unique platform in terms of online card game emulators in the fact that it is designed so that users can upload custom cards to an existing plugin and make them public for anyone to use. 

To do this you need to prepare the following:

# 1. Online hosting of your card images

Once you have created your custom cards through a tool like Photoshop or Strange Eons, you need to host them online. DragnCards does not host any images. Even plugin authors are required to set up their own hosting of card images for their plugin.

Luckily, hosting images online is not too difficult. I recommend using AWS S3 for this purpose. There are lots of guides online for how to do this.

The key detail, regardless of the hosting service you use, is that you must obtain direct URLs to all your card images. These URLs will end in ".jpg" or ".png". An example of a hosting service that *doesn't* work is Google Drive, because the URLs you get for those images are not direct image URLs.

Bad URL:
![Screenshot from 2025-01-30 00-49-39](https://github.com/user-attachments/assets/ab96a1b9-eabe-4c2d-9122-493f54ea2cdb)

Good URL:
![Screenshot from 2025-01-30 00-49-51](https://github.com/user-attachments/assets/fd5bb994-9d1e-4070-afa2-babba0feac30)



After you have the URLs for all your images, you can move to the next step.

# 2. Spreadsheet of your card information

To upload your cards to DragnCards, you will need a spreadsheet of card information in the correct format. To get a template for that format 

![image](https://github.com/user-attachments/assets/e62a4a83-c4c7-464a-b589-b4b497583756)


