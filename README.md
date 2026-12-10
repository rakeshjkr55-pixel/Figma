# Ex09 Event Registration Web Application
## Date:10/12/2026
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

<!DOCTYPE html>



<html lang="en">

  
<head>

  
  <meta charset="UTF-8" />
  
  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  
  
  <title>Tech Exhibition 2025</title>
  
  
  <style>
    

    
    * {
      
      
      box-sizing: border-box;
      
      
      font-family: 'Segoe UI', sans-serif;
      
      
      margin: 0;
      
      
      padding: 0;
      
      
    }
    
    body {
      
      background-color: #000;
      
      color: white;
      
      overflow-x: hidden;
      
      
    }
    
    .section {
      
      height: 100vh;
      
      display: flex;
      
      flex-direction: column;
      
      justify-content: center;
      
      align-items: center;
      
      padding: 2rem;
      
      background-size: cover;
      
      background-position: center;
      
    }
    
    .home {
      
      background-image: url('bg1.jpg');
      
    }
    
    .list {
      
      background-image: url('bg2.jpg');
      
    }
    
    .registration {
      
      background-image: url('bg3.jpg');
      
    }
    
    .confirmation {
      
      background-image: url('bg4.jpg');
      
    }
    
    .contact {
      
      background-image: url('bg5.jpg');
      
    }
    h1, h2, p {
      
      text-align: center;
      
      margin-bottom: 1rem;
    }
    
    .button {
      
      
      background-color: red;
      
      padding: 10px 20px;
      
      border: none;
      
      color: white;
      
      font-weight: bold;
      
      margin-top: 1rem;
      
      cursor: pointer;
      
      border-radius: 5px;
      
    }
    
    form {
      
      display: flex;
      
      flex-direction: column;
      
      gap: 0.8rem;
      
      width: 80%;
      
      max-width: 400px;
      
    }
    
    input, select {
      
      padding: 10px;
      
      border-radius: 5px;
      
      border: none;
    }
    
    .social-icons img {
      
      width: 30px;
      
      margin: 0 10px;
      
      filter: brightness(0) invert(1);
      
    }
    
  </style>
  
</head>


<body>
  
  <div class="section home" id="home">
    
    <img src="logo.png" alt="College Logo" style="width: 100px; margin-bottom: 1rem;">
    <h1 style="color: red; font-size: 2.5rem;">TECH EXHIBITION</h1>
    <p><i>Innovate. Inspire. Impact.</i></p>
    <button class="button" onclick="location.href='#list'">CLICK TO KNOW MORE</button>
  </div>

  <div class="section list" id="list">
    
    <h1 style="color: magenta;">TECHNICAL EVENTS</h1>
    <ul>
      <li>⚡ AI & ML Workshop 🤖</li>
      <li>⚡ Web Development Hackathon 💻</li>
      <li>⚡ IoT Expo 🌐</li>
      <li>⚡ Startup Pitch Fest 🚀</li>
      <li>⚡ Cloud Computing Seminar ☁</li>
      <li>⚡ Coding Challenge 👨‍💻</li>
    </ul>
    <button class="button" onclick="location.href='#registration'">REGISTER NOW</button>
  </div>

  <div class="section registration" id="registration">
    
    <h2 style="color: aqua;">EVENT REGISTRATION FORM</h2>
    <form onsubmit="event.preventDefault(); location.href='#confirmation';">
      <input type="text" placeholder="Full Name" required />
      <select required>
        <option value="">Gender</option>
        <option>Male</option>
        <option>Female</option>
        <option>Other</option>
      </select>
      <input type="date" placeholder="DOB" required />
      <input type="text" placeholder="Registration Number" required />
      <input type="text" placeholder="Department" required />
      <input type="tel" placeholder="Contact No" required />
      <input type="email" placeholder="Email ID" required />
      <select required>
        <option value="">Select Event</option>
        <option>AI & ML Workshop</option>
        <option>Web Development Hackathon</option>
        <option>IoT Expo</option>
        <option>Startup Pitch Fest</option>
        <option>Cloud Computing Seminar</option>
        <option>Coding Challenge</option>
      </select>
      <button class="button" type="submit">CONFIRM</button>
    </form>
  </div>

  <div class="section confirmation" id="confirmation">
    
    <h1 style="color: magenta;">THANK YOU FOR REGISTERING!</h1>
    <p>🎉 We’ll see you at the Tech Exhibition 2025. 🎉</p>
    <button class="button" onclick="location.href='#contact'">VIEW MORE</button>
  </div>

  <div class="section contact" id="contact">
    
    <h2 style="color: red;">CONTACT & VENUE INFORMATION</h2>
    <p>📍 Saveetha Engineering College</p>
    <p>📅 05 - 05 - 2025</p>
    <p>📞 +91 9999999999</p>
    <div class="social-icons">
      <img src="instagram-icon.png" alt="Instagram">
      <img src="linkedin-icon.png" alt="LinkedIn">
      <img src="facebook-icon.png" alt="Facebook">
    </div>
  </div>
</body>
</html>


## OUTPUT:
<img width="1659" height="684" alt="image" src="https://github.com/user-attachments/assets/b1f0c7a5-73b0-49eb-8b79-1377e20625c0" />




## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
