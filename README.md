Minimal Blog Card - devChallenges.io Solution
This is my solution to the Minimal Blog Card challenge from devChallenges.io. This project involved building a responsive, minimalist card component using modern CSS techniques like Flexbox and Media Queries.

Project Description
The goal of this project was to create a clean, aesthetically pleasing blog card that adapts seamlessly to different screen sizes. It features a specific "Design" badge, a main content area with a bold header, and a footer indicating the author.

Features
Fully Responsive: The card uses max-width and percentage-based widths to ensure it looks great on mobile, tablet, and desktop screens.

Modern Layout: Built using CSS Flexbox for perfect centering on the page.

Aesthetic Styling: Implements border-radius for soft corners, box-shadow for depth, and object-fit: cover to ensure images maintain their aspect ratio.

Semantic HTML: Uses proper header, footer, and anchor tags for better accessibility.

Reflection
Learning Experience
Working on this challenge helped me better understand how to control image dimensions within a container. I practiced:

Using border-radius to create specific shapes.

Mastering the difference between width and max-width for responsiveness.

Implementing subtle shadows to create a "floating" UI effect.

Challenges Encountered
Image Clipping: Initially, the image corners weren't rounding with the parent container. I solved this by using overflow: hidden on the wrapper and applying border-radius directly to the image.

Centering: Moving away from absolute positioning to Flexbox made the layout much more stable across different devices.