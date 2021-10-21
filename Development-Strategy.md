# Loruki

## Development Strategy

> <`Sanne` 

### Interface: Site online and logo
  > "As a user I want the website up and running"

- Site online
    - [ ] HTML: Check and make sure the site is live and check for potential bugs
    
 > "As a user I want to see the nice logo of the website"

- logo
    - [ ] HTML: add H1 class for logo
    - [ ] CSS:  h1,h2 { font-weight: 300; line-height: 1,2; margin: 10px 0;}
 
> `Sanne`>
***

> <`Tahmina`

### Interface: Site navigation and logo
  > "As a user, I want to have a navigation bar containing Home, Features, and Docs"

- logo and navbar links
    - [ ] HTML: add a logo in H1
    - [ ] HTML: one `ul` and 3 `li` for the navigations 
    - [ ] HTML: link `a` to hyperlink the pages
    - [ ] CSS: class `navbar` to style the navigations links
    - [ ] CSS: class `logo` to style the logo
    - [ ] CSS: class `container` to style all the header part
### Interface: Showcase text
  > "As a user, I want a short intro to the website"
   
- Showcase  text
   - [ ] HTML: `h1` title of the text
   - [ ] HTML: `p` the body of the text
   - [ ] CSS: class to style the showcase
   - [ ] CSS: grid

> `Tahmina`>

---
<`Alina`
<!-- Showcase include form section strategy start --by Alina-- -->
### Interface: Showcase include form section

> "As a user I want to have a short info about Loruki and there is a Read More link"

- info content
  - [ ] HTML: a header and a paragraph about what Loruki do #h1,p HTML: one read more link  
  - [ ] CSS: class showcase to style the showcase section   
  - [ ] CSS: class container and grid to style the info and form CSS: showcase-text, to style the info

> "As a user I want a form to request a demo"

- form content

  - [ ] HTML: a form including name, company name , email  
  - [ ] HTML: one send button  
  - [ ] CSS: class form-control to style the form   
  - [ ] CSS: btn and btn-primary to style the button
<!-- Showcase include form section strategy end --by Alina-- -->

### Interface: Stats section
> As a user I want to see ciphers of progress

- stats section-content

  - [ ]  HTML: stats section
  - [ ]  HTML: h3 title for introduction and numbers
  - [ ]  HTML: i tag for icon
  - [ ]  HTML: p tag for description name
  - [ ]  CSS: class to style the stats
  - [ ]  CSS: grid
`Alina`>

***

  - As a user, I want a Read More Button
  - As a user I want a form to request a demo
  - As a user I want to see ciphers of progress
  - As a user I can contact the company on github, facebook, and Instagram.
 

***

### Interface: Cli Section

<`ABU`

As a user, I should see a `container` with 2 `div`s
### `HTML`
 - There must be 1 `section` and its `class` is "cli"
 - There must be 1 `div` and its `class` is "container"
 - There must be a `grid`
 - There must be a `img` related to code.
 - Under that `container`, 2 `div`s.
 - Each `div` should have `h3` text and its `class` is "card"


### `CSS`
- `grid`
   >grid-template-columns: repeat(3, 1fr);

   >grid-template-rows: repeat(2, 1fr);


- `grid > *:first-chil`d
   >grid-column: 1 / span 2;

   >grid-row: 1 / span 2;

***

### Interface: Cloud Section

<`ABU`

As a user, I should see a `container` with 1 `div`
### `HTML`
 - There must be 1 `section` and its `class` is "cloud"
 - There must be 1 `div` and its `class` is "container"
 - There must be a `grid`
 - There must be a `img` related to code.
 - Under that `container`, 1 `div`.
 - In the `div` should have `h2` text and its `class` is "lg". And `p` text its `class` is "lead" "my-1". 
 - Also, there must be `img` related to clouding srevies.


### `CSS`
- `grid`
   >grid-template-columns: 4fr 3fr;

- 'h2'
   >font-weight: 300;

   >line-height: 1.2;

   >margin: 10px 0;

- `p`
   >margin: 10px 0;

- `img`
   >width: 100%;

***

### Interface: Languages Section

<`ABU`

As a user, I should see a `container` with 7 `div`s
### `HTML`
 - There must be 1 `section` and its `class` is "languages"
 - There must be `h2` text and its `class` is "md" "text-center" "my-2"
 - There must be 1 `div` and its `class` is "container"
 - Under that `container`, 7 `div`. Each `div`, there must be `img` related to programming languages.


### `CSS`
- `flex'
flex-wrap: wrap;

- `card`
   >text-align: center;

   >margin: 18px 10px 40px;

   >transition: transform 0.2s ease-in;


- `card` `h4`
   >font-size: 20px;

   >margin-bottom: 10px;


- `card:hover`
   >transform: translateY(-15px);

***

### Interface: Footer Section

<`ABU`

As a user, I should see a black section include `container` with 3 `div`s
### `HTML`
 - There must be 1 `section` and its `class` is "footer" "bg-dark" "py-5"
 - There must be 1 `div` and its `class` is "container" "grid" "grid-3"
 - There must be a `grid`
 - Under the "container" `div`
  1. `div` for the website name and copyrights
  2. `div` for list of links (Home, Features, Docs)
  3. "social" `div` with `fa` icons for (Github, Facebook, Instagram, Twiter) 


### `CSS`
- `social` `a`
   >margin: 0 10px;

- `fa-github:hover`
   >color: #000000;

- `fa-facebook:hover`
   >color: #1773EA;

- `fa-instagram:hover`
   >color: #B32E87;

- `fa-twitter:hover`
   >color: #1C9CEA;
