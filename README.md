# Personal Profile Card

I'm Amit Kumar Sah, a full stack developer based in Bengaluru. I built this card to share my skills, projects, and contact links on one page.

## Run it locally

Download or clone this repository and open [index.html](index.html) in a browser. The HTML, CSS, and JavaScript are all in that file. There's nothing to install.

## Explore the card

- Switch between light and dark mode using the button in the top-right corner. The page remembers your choice using `localStorage` when browser storage is available.
- Click **Next project** to browse Document Search, FinTrack, and Apna Video Call. Click a project title to open its repository or live demo.
- Click **Copy email** to copy my address. If the browser blocks clipboard access, a prompt lets you copy it manually.
- Use the GitHub and LinkedIn links to view my profiles.

## How it works

CSS Grid places the profile and projects side by side on screens at least 760 pixels wide. On smaller screens, the sections stack vertically.

JavaScript stores each project's name, description, and link in the `projects` array. The `nextProject()` function moves to the next entry and returns to the first after the last one. The `showProject()` function updates the card without reloading the page.

## Quick checks

1. Resize the browser and check that the card fits without horizontal scrolling.
2. Switch themes and refresh the page to check that your choice is saved.
3. Click **Next project** three times and check that Document Search appears again.
4. Click **Copy email** and paste the result into a text editor.


Folder Structure:

AveFold
├── index.html
