## Environment
|name|version|
|--|--| 
|npm|8.13.2|
|node|16.15.1|

## Project Directory 
<img width="550" alt="image" src="https://github.com/Gachon-LDC/.github/assets/60805546/34d65004-85f7-4c93-97d2-832dc50ba7a8">

- **public**: This directory contains static files for the web application. Typically, it includes HTML files, image files, and other resources.

- **assets**: This directory is used to store static resource files for the web application. It may contain images, CSS files, JavaScript files, and other assets used by the web application.
- **src**: This directory holds the source code of the web application. Major functionalities and logic are implemented here.

- **assets**: This directory is used to store static resource files for the React application. Unlike public/assets, this directory is meant to hold images, CSS files, JavaScript files, and other assets specifically used by the components.

- **components**: This directory contains reusable React components that can be used in various parts of the application.

- **css**: This subdirectory is used to store CSS files specific to the components. If you want to apply specific styles to a component, you can add files here.
- **fonts**: This directory is used to store font files used by the web application. You can add font files here to be utilized by the web application.

- **pages**: This directory contains components that define different pages of the application. Typically, routing is set up for each page.

  - **css**: This subdirectory is used to store CSS files specific to the pages. If you want to apply specific styles to a page, you can add files here.

- **services**: This directory is used to store services used by the web application. It typically includes files related to data fetching, data storage, and data manipulation.

  - **authentication**: This subdirectory contains files related to user authentication services.

  - **danceCategory**: This subdirectory contains files related to services related to dance categories.

  - **learn**: This subdirectory contains files related to learning-related services.

  - **video**: This subdirectory contains files related to video-related services.

**util**: This directory contains utility functions or helper files that are used in multiple parts of the application.


## App.js
<img width="836" alt="image" src="https://github.com/Gachon-LDC/.github/assets/60805546/f4c67862-014e-4b55-8eee-700abf6ec01f">

All renders are inside Context

## Services 
<img width="258" alt="image" src="https://github.com/Gachon-LDC/.github/assets/60805546/2011bcdd-ece6-49c2-b374-971c3b7a3e65">
he part responsible for communicating with each server through REST API and axios is handled in service.js, while API response and API call functions are processed in context.js to be accessed by all child pages through context.

 APIs and other sensitive information are managed globally through an environment (env) file, avoiding hardcoding.

## Opensource Libraries 
- canvas-confetti
- react-webcam
- react-bootstrap