# Ex08 Event Registration Web Application
## Date: 17-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
iphone16 - 1
index.html
```
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta charset="utf-8" />
  <link rel="stylesheet" href="globals.css">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="iphone">
    <img class="download" src="img/download-1.png" />
    <img class="logo" src="img/logo-1.png" />
    <div class="text-wrapper">GLAMOUR GALA</div>
    <div class="div">login</div>
    <img class="rectangle" src="img/rectangle-1.svg" />
    <div class="text-wrapper-2">Register</div>
    <img class="img" src="img/rectangle-2.svg" />
  </div>
</body>
</html>
```
gloabl.css
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

@font-face {
  font-family: "Jaini Purva-Regular";
  src: local("Jaini Purva-Regular");
}
```
style.css
```
@import url("https://fonts.googleapis.com/css2?family=Jaini+Purva&display=swap");

.iphone {
  background-color: #ffffff;
  width: 100%;
  min-width: 393px;
  min-height: 852px;
  position: relative;
}

.iphone .download {
  position: absolute;
  top: 0;
  left: 0;
  width: 393px;
  height: 852px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.iphone .logo {
  position: absolute;
  top: 42px;
  left: 98px;
  width: 197px;
  height: 194px;
  aspect-ratio: 1.02;
}

.iphone .text-wrapper {
  position: absolute;
  top: 266px;
  left: 98px;
  width: 259px;
  font-family: "Jaini Purva-Regular", "Jaini Purva", Helvetica;
  font-weight: 400;
  color: #0afbf7;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .div {
  position: absolute;
  top: 329px;
  left: 171px;
  width: 92px;
  font-family: "Jaini Purva-Regular", "Jaini Purva", Helvetica;
  font-weight: 400;
  color: #4b04f0;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle {
  top: 339px;
  width: 214px;
  position: absolute;
  left: 98px;
  height: 43px;
}

.iphone .text-wrapper-2 {
  position: absolute;
  top: 392px;
  left: 150px;
  font-family: "Jaini Purva-Regular", "Jaini Purva", Helvetica;
  font-weight: 400;
  color: #7f6ee0;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .img {
  top: 404px;
  width: 202px;
  position: absolute;
  left: 98px;
  height: 43px;
}
```
## OUTPUT:
<img width="1885" height="840" alt="figma exp" src="https://github.com/user-attachments/assets/2d91f004-724d-4a89-9c59-cdad1ee654b7" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
