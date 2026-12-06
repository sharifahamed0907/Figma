# Figma
Ex08 Event Registration Web Application
Date:
AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:
Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using Anima plugin.

CODE: 

  html code :
   ```
   
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="sign-in-panel" ><div class="div" ><div class="back-to-event" ><div class="left-arrow" ><img class="vector" src="img/image.svg" /></div>
<div class="back-label" >Back to event</div></div>
<div class="portal-label" >ATTENDEE PORTAL</div></div>
<div class="authentication" ><div class="sign-in-introduction" ><div class="registration-label" ><div class="section-label" >EVENT REGISTRATION</div></div>
<div class="sign-in-heading" >Sign in</div>
<p class="sign-in-description" >Sign in to register for Fieldwork Summit or manage your existing registration.</p></div>
<div class="credentials-and" ><div class="div-2" ><div class="div-3" ><div class="text-wrapper" >Email address</div>
<div class="email-address-input" ><div class="text-wrapper-2" >you@example.com</div></div></div>
<div class="div-3" ><div class="text-wrapper" >Password</div>
<div class="password-input" ><div class="text-wrapper-2" >Enter your password</div>
<div class="vector-wrapper" ><img class="img" src="img/vector.svg" /></div></div></div>
<div class="password-recovery" ><div class="reset-password-link" >Forgot password?</div></div></div>
<div class="sign-in-button" ><div class="sign-in-button-label" >Sign in</div>
<div class="vector-wrapper" ><img class="vector" src="img/vector-3.svg" /></div></div></div>
<div class="account-creation" ><div class="new-attendee-prompt" >New to Fieldwork?</div>
<div class="create-account-link" >Create an account</div></div></div>
<div class="div-2" ><div class="footer-divider" ></div>
<div class="div" ><div class="copyright" >© 2026 Fieldwork Summit</div>
<div class="contact-support" ><div class="support-link" >Get help</div>
<div class="external-link-arrow" ><img class="vector-2" src="img/vector-2.svg" /></div></div></div></div></div>
</body>
</html>
   ```
globals.css:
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

```
style.css:
```
.sign-in-panel {
  display: flex;
  flex-direction: column;
  min-height: 820px;
  align-items: center;
  justify-content: space-between;
  padding: 44px 48px 40px;
  position: relative;
  background-color: #f8f7f2;
}

.sign-in-panel .div {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.sign-in-panel .back-to-event {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.sign-in-panel .left-arrow {
  position: relative;
  width: 16px;
  height: 16px;
}

.sign-in-panel .vector {
  position: absolute;
  width: 82.71%;
  height: 78.54%;
  top: 21.46%;
  left: 17.29%;
}

.sign-in-panel .back-label {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #1b211b;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}

.sign-in-panel .portal-label {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #535c51;
  font-size: 11px;
  letter-spacing: 1.5px;
  line-height: 16px;
  white-space: nowrap;
}

.sign-in-panel .authentication {
  display: flex;
  flex-direction: column;
  width: 416px;
  align-items: flex-start;
  gap: 29px;
  position: relative;
  flex: 0 0 auto;
}

.sign-in-panel .sign-in-introduction {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.sign-in-panel .registration-label {
  display: inline-flex;
  align-items: flex-start;
  padding: 5px 10px;
  position: relative;
  flex: 0 0 auto;
  background-color: #eaf4d5;
  border-radius: 4px;
  overflow: hidden;
}

.sign-in-panel .section-label {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #35482c;
  font-size: 10px;
  letter-spacing: 1.2px;
  line-height: 14px;
  white-space: nowrap;
}

.sign-in-panel .sign-in-heading {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #1b211b;
  font-size: 52px;
  letter-spacing: -2.6px;
  line-height: 58px;
  white-space: nowrap;
}

.sign-in-panel .sign-in-description {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #535c51;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 23px;
}

.sign-in-panel .credentials-and {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 23px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.sign-in-panel .div-2 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 18px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.sign-in-panel .div-3 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.sign-in-panel .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #1b211b;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.sign-in-panel .email-address-input {
  display: flex;
  height: 52px;
  align-items: center;
  justify-content: space-around;
  gap: 12px;
  padding: 0px 15px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #bec4b9;
}

.sign-in-panel .text-wrapper-2 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #535c51;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}

.sign-in-panel .password-input {
  height: 52px;
  align-items: center;
  justify-content: space-between;
  padding: 0px 15px;
  background-color: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #bec4b9;
  display: flex;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.sign-in-panel .vector-wrapper {
  position: relative;
  width: 20px;
  height: 20px;
}

.sign-in-panel .img {
  position: absolute;
  width: 95.21%;
  height: 76.46%;
  top: 23.54%;
  left: 4.79%;
}

.sign-in-panel .password-recovery {
  align-items: flex-start;
  justify-content: flex-end;
  flex: 0 0 auto;
  display: flex;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.sign-in-panel .reset-password-link {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #36582c;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 20px;
  text-decoration: underline;
  white-space: nowrap;
}

.sign-in-panel .sign-in-button {
  display: flex;
  height: 54px;
  align-items: center;
  justify-content: space-between;
  padding: 0px 18px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ddfe72;
  border-radius: 8px;
  overflow: hidden;
}

.sign-in-panel .sign-in-button-label {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #1b211b;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.sign-in-panel .account-creation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.sign-in-panel .new-attendee-prompt {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #535c51;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}

.sign-in-panel .create-account-link {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #36582c;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
  text-decoration: underline;
  white-space: nowrap;
}

.sign-in-panel .footer-divider {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 1px;
  background-color: #dbded3;
}

.sign-in-panel .copyright {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #535c51;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.sign-in-panel .contact-support {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  position: relative;
  flex: 0 0 auto;
}

.sign-in-panel .support-link {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #1b211b;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.sign-in-panel .external-link-arrow {
  position: relative;
  width: 14px;
  height: 14px;
}

.sign-in-panel .vector-2 {
  position: absolute;
  width: 78.54%;
  height: 78.54%;
  top: 21.46%;
  left: 21.46%;
}

```
OUTPUT:

<img width="1597" height="1017" alt="image" src="https://github.com/user-attachments/assets/523fc8be-8240-420d-98b8-d54d85e6b039" />

RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
