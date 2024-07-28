
## Home

Welcome to **The Film Fusion** Wiki!

**The Film Fusion** is a sleek and intuitive movie search and discovery web application, powered by The Movie Database (TMDB) API. Whether you're looking for trending movies or detailed information on your favorite films, The Film Fusion has you covered.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Features](#features)
3. [Technologies Used](#technologies-used)
4. [Installation](#installation)
5. [Usage](#usage)
6. [Code Structure](#code-structure)
7. [API Reference](#api-reference)
8. [Contributing](#contributing)
9. [FAQ](#faq)
10. [Contact](#contact)

---

## Getting Started

### Prerequisites

To run The Film Fusion locally, you need:

- A modern web browser (e.g., Google Chrome, Mozilla Firefox)
- Internet connection to fetch movie data from the TMDB API

---

## Features

- **Search Movies**: Easily find movies by typing keywords into the search bar.
- **Trending Movies**: Stay updated with the latest trending movies.
- **Movie Details**: Click on any movie card to access comprehensive details, including rating, release date, languages, runtime, budget, genres, overview, and trailer.
- **Favorite Movies**: Save movies to your favorites list for easy access later.

---

## Technologies Used

- **HTML5**: For the structure of the application.
- **CSS3**: For styling and responsive design.
- **JavaScript (ES6)**: For dynamic content and user interactions.
- **TMDB API**: To fetch and display movie data.

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/gulshanpunde/The-Film-Fusion.git
```

### Navigate to the Project Directory

```bash
cd The-Film-Fusion
```

### Open `index.html`

Open the `index.html` file in your preferred web browser to start using the app.

---

## Usage

1. **Search for Movies**: Enter a keyword in the search bar and click the "Search" button. The results will be displayed below.
2. **View Trending Movies**: Scroll to the "Trending Movies" section to see the latest trending films.
3. **Detailed Movie Information**: Click any movie card to open a popup with detailed information about the movie.
4. **Add to Favorites**: Click the heart icon in the movie details popup to add the movie to your favorites. Access your favorites in the "My Favourite Movies" section.

---

## Code Structure

- `index.html`: The main HTML file containing the structure of the web application.
- `styles.css`: The CSS file for styling the application.
- `script.js`: The JavaScript file containing logic for fetching movie data, handling user interactions, and updating the DOM.

---

## API Reference

### The Movie Database (TMDB) API

**The Film Fusion** uses The Movie Database (TMDB) API to fetch movie data. 

#### Base URL

```
https://api.themoviedb.org/3
```

#### Endpoints

- **Search Movies**: `/search/movie`
- **Trending Movies**: `/trending/movie/day`
- **Movie Details**: `/movie/{movie_id}`

#### Authentication

To authenticate API requests, include your API key in the query parameters:

```
?api_key=YOUR_API_KEY
```

---

## Contributing

Contributions are welcome! Here’s how you can help:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit them (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a Pull Request.

---

## FAQ

**Q: How do I get an API key for TMDB?**

A: You can get an API key by signing up on [The Movie Database](https://www.themoviedb.org/) and requesting an API key from your account settings.

**Q: Why isn't the search functionality working?**

A: Ensure you have a stable internet connection and a valid TMDB API key configured in your `script.js` file.

---

## Contact

For questions, suggestions, or feedback, please reach out to me:

- **Gulshan Punde**
- **Email**: [gulshanpunde1@gmail.com](mailto:gulshanpunde1@gmail.com)
- **GitHub**: [GulshanPunde](https://github.com/GulshanPunde)

---

Happy movie discovering with The Film Fusion!
```
