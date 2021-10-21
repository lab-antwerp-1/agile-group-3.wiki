<`ABU`
As a user, I should see a `container` with 3 `div`s (Deployments, Published, Projects)
### `HTML`
 - There must be 1 `section` and its `class` is "stats"
 - There must be 1 `div` and its `class` is "container"
 - There must be a `welcome` sentence and its `class` is "stats-heading".
 - Under that `container`, 3 `div`s.
 - Each div should have 
    - `fa` icon related to the div.
    - Numbers as "stats" related to the div.
    - `h3` header with one of these words (Deployments, Published, Projects).


### `CSS`
- `section`: stats
   >padding-top: 100px;

   >animation: slideInFromBottom 1s ease-in;

- `class`: stats-heading
   >max-width: 500px;

   >margin: auto;

- `class`: h3
   >font-size: 35px;

- `class`: p
  >font-size: 20px;

  >font-weight: bold;