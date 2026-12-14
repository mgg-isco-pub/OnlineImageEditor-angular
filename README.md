# OIE-ng

OIE aims to be an Online Image Editor inspired in some ways by GIMP and others. It works on desktop and mobile

It currently supports 
 - adding, editing, removing layers (text, images)
 - positioning, rotating and scaling layers 
 - change layer order
 - duplicating layers

![image](https://user-images.githubusercontent.com/2321661/160521310-41a181cf-5d4a-4105-9bb5-8ede7b03a2a6.png)

Planned: text styling (size, color, font), export as image and as a JSON *.oie design file, load designs.

For a full list of all the features/ideas to be implemented check the Note.txt that is part of the code - https://github.com/mauriciogracia/OIE-ng/blob/main/Notes.txt 

## Running

Requires an old Node version (nvm, Node 12) because the project uses Angular 12.

```bash
npm ci
ng serve   # http://localhost:4200/
ng test    # unit tests
```

## License

This project is free to use and fork for non-commercial purposes under the terms of the [LICENSE](LICENSE) (MIT License with Commons Clause). The Commons Clause prohibits selling the software, including offering it as a paid hosted, SaaS or support service, without a separate commercial license. For commercial inquiries, contact mgg.isco@gmail.com.
