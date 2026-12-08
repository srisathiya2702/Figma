# Ex09 Event Registration Web Application
## Date:08.12.2026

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
```
LOGIN HTML:
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="INTRO" ><img class="sec-logo" src="img/sec-logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >LOGIN</div>
<img class="img" src="img/rectangle-3.svg" />
<div class="div" >Password:</div>
<div class="text-wrapper-2" >Username:</div>
<img class="line" src="img/line-1.svg" />
<img class="rectangle-2" src="img/rectangle-2.svg" /></div>
</body>
</html>
LOGIN CSS:
.INTRO {
  background-color: #9483f4;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.INTRO .sec-logo {
  position: absolute;
  top: 5px;
  left: 0;
  width: 412px;
  height: 83px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.INTRO .rectangle {
  position: absolute;
  top: 230px;
  left: 33px;
  width: 357px;
  height: 457px;
  background-color: #d9d9d9;
}

.INTRO .text-wrapper {
  position: absolute;
  top: 552px;
  left: 170px;
  width: 99px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.INTRO .img {
  position: absolute;
  top: 415px;
  left: 195px;
  width: 184px;
  height: 49px;
}

.INTRO .div {
  position: absolute;
  top: 416px;
  left: 59px;
  width: 136px;
  transform: rotate(0.47deg);
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.INTRO .text-wrapper-2 {
  position: absolute;
  top: 298px;
  left: 59px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.INTRO .line {
  position: absolute;
  top: 321px;
  left: 206px;
  width: 6px;
  height: 1px;
  object-fit: cover;
}

.INTRO .rectangle-2 {
  position: absolute;
  top: 291px;
  left: 195px;
  width: 184px;
  height: 47px;
}
EVENT HTML:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="EVENT" ><img class="COOKING-IMAGE" src="img/COOKING-IMAGE-1.png" />
<div class="text-wrapper" >COOKING EVENT:</div>
<p class="FLAVOUR-FEST-TASTE" ><span class="span" >FLAVOUR FEST<br/></span>
<span class="text-wrapper-2" ><br/></span>
<span class="text-wrapper-3" >TASTE THE MAGIC<br/></span>
<span class="text-wrapper-2" ><br/></span>
<span class="text-wrapper-4" >COOKING CARNIVAL<br/></span>
<span class="text-wrapper-2" ><br/></span>
<span class="text-wrapper-5" >KITCHEN KINGS<br/></span>
<span class="text-wrapper-2" ><br/></span>
<span class="text-wrapper-6" >FLAVOURS OF INDIA<br/></span>
<span class="text-wrapper-2" ><br/></span>
<span class="text-wrapper-7" >COOK AND CELEBRATE</span></p></div>
</body>
</html>
EVENT CSS:
.EVENT {
  background-color: #f02390;
  width: 100%;
  min-width: 407px;
  min-height: 917px;
  display: flex;
  flex-direction: column;
}

.EVENT .COOKING-IMAGE {
  width: 407px;
  height: 207px;
  aspect-ratio: 2;
  object-fit: cover;
}

.EVENT .text-wrapper {
  margin-left: 29px;
  width: 305px;
  height: 44px;
  margin-top: 38px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #41e847;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENT .FLAVOUR-FEST-TASTE {
  margin-left: 17px;
  width: 387px;
  height: 429px;
  margin-top: 72px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENT .span {
  color: #201919;
}

.EVENT .text-wrapper-2 {
  color: #ffffff;
}

.EVENT .text-wrapper-3 {
  color: #282121;
}

.EVENT .text-wrapper-4 {
  color: #141212;
}

.EVENT .text-wrapper-5 {
  color: #191616;
}

.EVENT .text-wrapper-6 {
  color: #312c2c;
}

.EVENT .text-wrapper-7 {
  color: #413434;
}
REGISTRATION HTML:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="registration" ><div class="text-wrapper" >REGISTRATION FORM:</div>
<div class="div" >FULL NAME:</div>
<div class="rectangle" ></div>
<p class="GENDER" ><span class="span" >GENDER</span>
<span class="text-wrapper-2" >:</span></p>
<div class="rectangle-2" ></div>
<div class="text-wrapper-3" >AGE:</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-4" >REGISTER NO:</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-5" >EVENTS:</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-6" >MOBILE NO:</div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-7" >CLICK HERE</div></div>
</body>
</html>
REGISTRATION CSS:
.registration {
    background-color: #1ee67b;
    width: 100%;
    min-width: 412px;
    min-height: 917px;
    position: relative;
}

.registration .text-wrapper {
    position: absolute;
    top: 32px;
    left: 16px;
    width: 383px;
    font-family: "Instrument Serif-Regular", Helvetica;
    font-weight: 400;
    color: #530be2;
    font-size: 48px;
    letter-spacing: 0;
    line-height: normal;
}

.registration .div {
    position: absolute;
    top: 127px;
    left: 16px;
    width: 190px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #171414;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
}

.registration .rectangle {
    top: 127px;
    left: 206px;
    width: 193px;
    height: 39px;
    position: absolute;
    background-color: #d9d9d9;
}

.registration .GENDER {
    position: absolute;
    top: 231px;
    left: 16px;
    width: 137px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: transparent;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
    white-space: nowrap;
}

.registration .span {
    color: #161414;
}

.registration .text-wrapper-2 {
    color: #ffffff;
}

.registration .rectangle-2 {
    top: 231px;
    left: 153px;
    width: 246px;
    height: 43px;
    position: absolute;
    background-color: #d9d9d9;
}

.registration .text-wrapper-3 {
    position: absolute;
    top: 347px;
    left: 16px;
    width: 83px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #0f0e0e;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
}

.registration .rectangle-3 {
    top: 347px;
    left: 110px;
    width: 289px;
    height: 47px;
    position: absolute;
    background-color: #d9d9d9;
}

.registration .text-wrapper-4 {
    position: absolute;
    top: 472px;
    left: 16px;
    width: 160px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #181818;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
}

.registration .rectangle-4 {
    top: 472px;
    left: 171px;
    width: 228px;
    height: 78px;
    position: absolute;
    background-color: #d9d9d9;
}

.registration .text-wrapper-5 {
    position: absolute;
    top: 619px;
    left: 16px;
    width: 124px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #1e1c1c;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
}

.registration .rectangle-5 {
    top: 619px;
    left: 132px;
    width: 267px;
    height: 52px;
    position: absolute;
    background-color: #d9d9d9;
}

.registration .text-wrapper-6 {
    position: absolute;
    top: 736px;
    left: 16px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #232020;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
}

.registration .rectangle-6 {
    top: 736px;
    left: 191px;
    width: 208px;
    height: 47px;
    position: absolute;
    background-color: #d9d9d9;
}

.registration .text-wrapper-7 {
    position: absolute;
    top: 845px;
    left: 132px;
    width: 176px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #1f3aea;
    font-size: 32px;
    letter-spacing: 0;
    line-height: normal;
}
ANDROID HTML:
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="sec-logo" src="img/sec-logo-2.png">
<img class="background-image" src="img/background-image-cook-1.png" />
<div class="text-wrapper" >THANK YOU</div>
<p class="div" >GOOD FOOD , GREAT MEMORIES!</p>
<div class="text-wrapper-2" >KEEP COOKING, KEEP SMILING</div>
<div class="text-wrapper-3" >END....</div>
</body>
</html>
ANDROID CSS:
 .android-compact {
  background-color: #1fd1d4;
  overflow: hidden;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .sec-logo {
  position: absolute;
  top: -1px;
  left: -16px;
  width: 591px;
  height: 119px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-compact .background-image {
  position: absolute;
  top: 118px;
  left: 0;
  width: 412px;
  height: 263px;
  aspect-ratio: 1.57;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 410px;
  left: 115px;
  width: 226px;
  font-family: "Italiana-Regular", Helvetica;
  font-weight: 400;
  color: #eb050c;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 474px;
  left: 23px;
  width: 393px;
  font-family: "Istok Web-Regular", Helvetica;
  font-weight: 400;
  color: #ac0ef0;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 660px;
  left: 23px;
  width: 352px;
  font-family: "Istok Web-Regular", Helvetica;
  font-weight: 400;
  color: #c308c0;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 826px;
  left: 153px;
  font-family: "Istok Web-Regular", Helvetica;
  font-weight: 400;
}
```
## OUTPUT:
<img width="1907" height="1067" alt="Screenshot 2026-12-07 203906" src="https://github.com/user-attachments/assets/bcb11b44-35ff-4d94-b567-b3290c988f24" />

<img width="1917" height="1060" alt="Screenshot 2026-12-08 100744" src="https://github.com/user-attachments/assets/742bc6a1-26f3-438d-95fd-8f56fc07aa94" />

<img width="1915" height="1078" alt="Screenshot 2026-12-08 102348" src="https://github.com/user-attachments/assets/8f91042b-9871-4ed9-bdc3-05df2cc27b22" />

<img width="1900" height="1062" alt="Screenshot 2026-12-08 104100" src="https://github.com/user-attachments/assets/586797d1-16e6-462e-b890-bfee710bed17" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
