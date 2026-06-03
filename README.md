# BlazorFormApp

A Blazor Server user registration form app with DataAnnotations validation.

## Features
- User registration form (First Name, Last Name, Email)
- DataAnnotations validation with EditForm
- Real-time validation messages
- Success message on valid submission
- Glassmorphism dark UI design

## Tech Stack
- Blazor Server (.NET 10)
- EditForm + DataAnnotationsValidator
- Interactive Server Rendering


## How It Works
EditForm uses DataAnnotationsValidator to validate the bound model. OnValidSubmit fires only when all fields pass validation rules.


## Status
Project complete - form validation working correctly.
