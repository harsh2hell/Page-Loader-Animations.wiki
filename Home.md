# Page Loader Animation

Welcome to the Page Loader Animation project! This repository contains multiple creative and fun CSS & HTML page loader animations that can be used to enhance the user experience on your website or app. These loaders can be easily integrated into any web project.

## Table of Contents

[Introduction](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#introduction)
[Features](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#features)
[How to Use](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#how-to-use)
[Available Animations](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#available-animations)
[Customization](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#customization)
[Contributing](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#contributing)
[License](https://github.com/harsh2hell/Page-Loader-Animations/wiki/_new#license)

## Introduction

A page loader animation is an animation that appears on a webpage while the page content is loading. It provides visual feedback to users that something is happening in the background and improves the user experience, especially when loading heavy content.

In this repository, you’ll find a collection of various loader animations that you can easily implement in your projects. The loaders are created using pure HTML and CSS, ensuring they’re lightweight and easy to customize.

## Features

Lightweight: Built with HTML & CSS, no external libraries required.
Responsive: Works well on all screen sizes, from mobile to desktop.
Simple Setup: Easily add the loader to your project by copying the HTML and CSS code.
Customizable: Customize colors, speed, size, and more to match your project’s design.
Multiple Animations: A variety of loaders to choose from, including circular, linear, and spinning types.

## How to Use

To use a page loader animation in your project, follow these simple steps:

1.  Choose Your Loader - Pick any of the loader animations provided in this repository. Each loader has its own HTML and CSS code.

2. Add the HTML Code - Copy the HTML code for your chosen loader and paste it into the body of your webpage where you want the loader to appear.

      <!-- Example Loader -->
      <div class="loader"></div>

3. Add the CSS Code - Copy the CSS code provided for the loader and paste it into your styles.css file or inside the <style> tags in your HTML document.

       /* Example Loader Styles */
       .loader {
          border: 4px solid #f3f3f3;
          border-top: 4px solid #3498db;
          border-radius: 50%;
          width: 50px;
          height: 50px;
          animation: spin 2s linear infinite;
        }

        @keyframes spin {
          0% { transform: rotate(0deg); }
          100% { transform: rotate(360deg); }
        }

4. Modify to Fit Your Needs
You can modify the size, color, speed, and other aspects of the loader by editing the CSS code. For example:

Change the border color to match your theme.
Adjust the animation speed by changing the duration in the animation property.
Available Animations

## Here’s a list of the different page loader animations available in this repository:

* Spinner Loader: A simple rotating circle loader.
* Bouncing Dots: Three dots that bounce in a sequence.
* Bar Loader: A loading bar that fills over time.
* Heart Loader: A heart-shaped loader with an animated heartbeat effect.
* Dots Loader: A set of dots that pulse in and out.
* Ripple Loader: A ripple effect loader, like a drop in water.
* Circular Loader: A circular loader that expands and contracts.
* Fading Loader: Circular loader that fades in and out.
* Rotating Squares: Small squares rotating in a cycle.
* Pulsing Circle: A circular loader that pulses and grows.
<body>Each animation has an HTML and CSS example provided in the repository.</body>

## Customization

You can easily customize each loader to fit your needs by editing the CSS properties.

## Customize Colors:
To change the loader's color, modify the border-color or other relevant color properties.

     .loader {
       border-top: 4px solid #ff6347; /* Change this to your desired color */
    }


Customize Size:
To change the loader's size, modify the width and height properties.

     .loader {
       width: 80px;   /* Increase or decrease size */
       height: 80px;
    }

Customize Speed:
To adjust the speed of the animation, change the duration in the animation property.

     .loader {
       animation: spin 1s linear infinite; /* Faster loader */
    }

## Contributing

We welcome contributions to improve and expand this repository! To contribute:

Fork the repository and create your own branch.

Make changes or add new loader animations.

Create a pull request with a detailed description of the changes.

Please make sure that your code follows the existing style and includes appropriate documentation.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

Enjoy the Animations! 🎨✨
Feel free to explore, modify, and use the loaders in your web projects. If you have any questions or need help with the setup, don't hesitate to open an issue on the repository!

This format includes a Table of Contents for easy navigation, sections for how to use and customization, and a license section for proper attribution. You can add or remove sections based on your project needs!

Let me know if you need any changes or further adjustments! 😊