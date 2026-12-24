# Ex09 Event Registration Web Application
## Date:24/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta charset="utf-8">
<title>Competitions</title>
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="items-page">
<header>
<img
        class="saveetha-logo"
        src="img/saveetha-logo-1.png"
        alt="Saveetha Engineering College Autonomous, affiliated to Anna University, TNEA code 1216"
      >
</header>
<form aria-labelledby="competitions-heading">
<h1 class="text-wrapper" id="competitions-heading">Competitions:</h1>
<fieldset aria-label="Available competitions">
<input
          class="ellipse"
          id="lemon-and-spoon"
          name="competition"
          type="radio"
          value="lemon-and-spoon"
        >
<label class="div" for="lemon-and-spoon">Lemon and Spoon</label>
<input
          class="ellipse-3"
          id="running"
          name="competition"
          type="radio"
          value="running"
        >
<label class="text-wrapper-2" for="running">Running</label>
<input
          class="ellipse-5"
          id="tug-of-war"
          name="competition"
          type="radio"
          value="tug-of-war"
        >
<label class="text-wrapper-3" for="tug-of-war">Tug of war</label>
<input
          class="ellipse-4"
          id="fireless-cooking"
          name="competition"
          type="radio"
          value="fireless-cooking"
        >
<label class="text-wrapper-4" for="fireless-cooking">Fireless cooking</label>
<input
          class="ellipse-2"
          id="musical-chair"
          name="competition"
          type="radio"
          value="musical-chair"
        >
<label class="text-wrapper-5" for="musical-chair">Musical chair</label>
</fieldset>
</form>
</main>
</body>
</html>

style.css
.items-page {
  background-color: #ec8ff1;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.items-page .text-wrapper {
  position: absolute;
  top: 166px;
  left: 42px;
  width: 256px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #600a64;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.items-page .div {
  position: absolute;
  top: 218px;
  left: 207px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.items-page .text-wrapper-2 {
  position: absolute;
  top: 282px;
  left: 207px;
  width: 145px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.items-page .text-wrapper-3 {
  position: absolute;
  top: 358px;
  left: 207px;
  width: 181px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.items-page .text-wrapper-4 {
  position: absolute;
  top: 434px;
  left: 207px;
  width: 345px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.items-page .text-wrapper-5 {
  position: absolute;
  top: 514px;
  left: 207px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.items-page .ellipse {
  top: 221px;
  position: absolute;
  left: 160px;
  width: 25px;
  height: 31px;
  background-color: #d9d9d9;
  border-radius: 12.5px / 15.5px;
  box-shadow: inset 0px 4px 4px #00000040;
}

.items-page .ellipse-2 {
  top: 522px;
  position: absolute;
  left: 160px;
  width: 25px;
  height: 31px;
  background-color: #d9d9d9;
  border-radius: 12.5px / 15.5px;
  box-shadow: inset 0px 4px 4px #00000040;
}

.items-page .ellipse-3 {
  top: 296px;
  position: absolute;
  left: 160px;
  width: 25px;
  height: 31px;
  background-color: #d9d9d9;
  border-radius: 12.5px / 15.5px;
  box-shadow: inset 0px 4px 4px #00000040;
}

.items-page .ellipse-4 {
  top: 443px;
  position: absolute;
  left: 160px;
  width: 25px;
  height: 31px;
  background-color: #d9d9d9;
  border-radius: 12.5px / 15.5px;
  box-shadow: inset 0px 4px 4px #00000040;
}

.items-page .ellipse-5 {
  top: 369px;
  position: absolute;
  left: 160px;
  width: 25px;
  height: 31px;
  background-color: #d9d9d9;
  border-radius: 12.5px / 15.5px;
  box-shadow: inset 0px 4px 4px #00000040;
}

.items-page .saveetha-logo {
  position: absolute;
  top: 42px;
  left: 42px;
  width: 569px;
  height: 115px;
  aspect-ratio: 4.97;
  object-fit: cover;
}
.items-page {
  background-color: #ec8ff1;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.items-page form,
.items-page fieldset {
  margin: 0;
  padding: 0;
  border: 0;
}

.items-page .text-wrapper {
  position: absolute;
  top: 166px;
  left: 42px;
  width: 256px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #600a64;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.items-page .div {
  position: absolute;
  top: 218px;
  left: 207px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .text-wrapper-2 {
  position: absolute;
  top: 282px;
  left: 207px;
  width: 145px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  cursor: pointer;
}

.items-page .text-wrapper-3 {
  position: absolute;
  top: 358px;
  left: 207px;
  width: 181px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  cursor: pointer;
}

.items-page .text-wrapper-4 {
  position: absolute;
  top: 434px;
  left: 207px;
  width: 345px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  cursor: pointer;
}

.items-page .text-wrapper-5 {
  position: absolute;
  top: 514px;
  left: 207px;
  font-family: "Abhaya Libre SemiBold-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .ellipse,
.items-page .ellipse-2,
.items-page .ellipse-3,
.items-page .ellipse-4,
.items-page .ellipse-5 {
  position: absolute;
  left: 160px;
  width: 25px;
  height: 31px;
  margin: 0;
  padding: 0;
  appearance: none;
  -webkit-appearance: none;
  background-color: #d9d9d9;
  border: 0;
  border-radius: 12.5px / 15.5px;
  box-shadow: inset 0 4px 4px #00000040;
  cursor: pointer;
}

.items-page .ellipse {
  top: 221px;
}

.items-page .ellipse-2 {
  top: 522px;
}

.items-page .ellipse-3 {
  top: 296px;
}

.items-page .ellipse-4 {
  top: 443px;
}

.items-page .ellipse-5 {
  top: 369px;
}

.items-page .ellipse:checked,
.items-page .ellipse-2:checked,
.items-page .ellipse-3:checked,
.items-page .ellipse-4:checked,
.items-page .ellipse-5:checked {
  background-color: #d9d9d9;
}

.items-page .ellipse:focus-visible,
.items-page .ellipse-2:focus-visible,
.items-page .ellipse-3:focus-visible,
.items-page .ellipse-4:focus-visible,
.items-page .ellipse-5:focus-visible {
  outline: 3px solid #4a90e2;
  outline-offset: 3px;
}

.items-page .saveetha-logo {
  position: absolute;
  top: 42px;
  left: 42px;
  width: 569px;
  height: 115px;
  aspect-ratio: 4.97;
  object-fit: cover;
}
```

## OUTPUT:
<img width="1435" height="677" alt="Screenshot 2026-12-24 141143" src="https://github.com/user-attachments/assets/c726f3da-e6a3-4d11-adce-0f52fc52f19e" />
<img width="1437" height="702" alt="Screenshot 2026-12-24 141209" src="https://github.com/user-attachments/assets/38d7cf55-b74e-41ef-aa71-dd1119b952f6" />
<img width="1421" height="697" alt="Screenshot 2026-12-24 141230" src="https://github.com/user-attachments/assets/2a2938dc-acc2-4cd2-9de6-40393074071f" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
