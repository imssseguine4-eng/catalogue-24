# The Professional Shopper Blog

This repository contains the static HTML and CSS files for "The Professional Shopper," an analytical companion blog for the main `cataloguethisweek.com` website. The site is designed to provide professional, data-driven analysis on how to shop strategically at various international supermarkets, built entirely without JavaScript.

## Project Overview

The blog's purpose is to empower consumers with expert insights and strategies for value optimization. It features in-depth articles that dissect weekly flyers, loyalty programs, and the business models of major supermarkets. It supports the main `cataloguethisweek.com` platform by providing high-value, authoritative content that drives traffic from users seeking to become more strategic shoppers.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** English (US)
*   **Theme:** Magazine / Editorial (Utilizing a clean, grid-based layout and a professional color palette of dark gray, white, and a deep blue accent).
*   **Font:** Roboto Slab (A strong, readable serif font from Google Fonts, chosen for its authoritative, editorial feel).
*   **Tone of Voice:** Professional & Authoritative

This results in a blog with a sharp, credible, and sophisticated feel that positions smart shopping as a financial skill.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the magazine theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid for a seamless experience on all screen sizes.
*   **Dependencies:** The only external resource is the "Roboto Slab" font fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Features the latest analytical articles
├── offers.html                 # A professional directory of weekly flyers by country
├── about.html                  # About Us page explaining our mission of expert analysis
├── contact.html                # A clean, professional contact page
├── styles.css                  # All CSS styles for the website
├── article-costco-us.html      # Analysis of bulk buying strategy (US)
├── article-lidl-uk.html        # Analysis of the Lidl Plus app and weekly offers (UK)
├── article-rewe-de.html        # Analysis of the REWE Prospekt and Payback program (DE)
├── article-no-frills-ca.html   # Analysis of the No Frills flyer and PC Optimum (CA)
├── article-coles-au.html       # Analysis of the Coles catalogue and Flybuys (AU)
├── article-checkers-za.html    # Analysis of Checkers Xtra Savings program (ZA)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding a new analysis is straightforward:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-analysis.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-costco-us.html`) and paste it into your new file.
3.  **Update Head Content:** In the `<head>` section, update the `<title>` and `<meta>` description/keywords tags to reflect the new article's topic.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word analysis, maintaining the professional and authoritative tone.
6.  **Update Sidebars:** Update the "Related Analyses" list in your new article's sidebar. It is also best practice to add a link to your new analysis in the sidebars of the *other* existing articles.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Recent Analyses" section. Update the link, title, and excerpt to point to your new article file.
