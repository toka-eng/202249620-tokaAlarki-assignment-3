# Technical Documentation – Assignment 3

## Overview

This project is an advanced version of the personal portfolio website developed in Assignments 1 and 2. It adds external API integration, more complex JavaScript logic, improved state management, and better user interaction.

## API Integration

The website integrates with the GitHub API to fetch and display public repositories dynamically.

API used:
`https://api.github.com/users/toka-eng/repos`

The fetched data is displayed inside a dedicated GitHub section. Each repository card includes:
- repository name
- description
- repository link

If the request fails, a user-friendly error message is shown.

## Complex Logic

The Projects section includes both filtering and sorting features.

### Filtering
Users can filter projects by category:
- All
- Java
- Web
- Team

This is implemented using `data-category` attributes and JavaScript conditions.

### Sorting
Users can sort projects by title:
- Default
- A-Z
- Z-A

Sorting is handled by reading each card’s `data-title` value and reordering the project elements in the DOM.

## State Management

The website stores and manages user state using localStorage.

### Theme Preference
The selected dark/light mode is saved in localStorage and restored when the user revisits the page.

### Visitor Name
The visitor can enter their name, and the website saves it in localStorage. When the page reloads, the saved name is displayed again.

## User Interaction Features

The website includes the following interactive features:

- Show More / Show Less button in the About section
- Dark/Light theme toggle
- Save visitor name feature
- Project filtering and sorting
- Contact form validation
- Back to Top button
- Dynamic GitHub repositories section

## Error Handling and Feedback

Several user feedback features were implemented:

- loading message while GitHub repositories are fetched
- error message if the GitHub API request fails
- empty message if no projects match the selected filter
- validation messages for the contact form
- success message when the form passes all checks

## Performance Considerations

To improve performance:

- a simple folder structure was maintained
- unnecessary files and code were removed
- reusable CSS and JavaScript logic were used
- lightweight images and efficient styling were preferred

## Responsive Design

Responsive design was implemented using:
- Flexbox for navigation and controls
- CSS Grid for skills, projects, and GitHub repository cards
- media queries for mobile and tablet layouts

The layout was tested on different screen sizes using browser resizing and DevTools.

## Testing

The website was tested for:

- API loading and failure behavior
- project filtering and sorting
- dark/light theme persistence
- visitor name saving
- contact form validation
- responsive design on mobile, tablet, and desktop

## Conclusion

This assignment demonstrates clear progress beyond the previous assignments by integrating external data, implementing more advanced logic, managing state effectively, and improving overall user experience.