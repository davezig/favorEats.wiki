# favorEats is a goodreads.com clone that allows tracking of restaurants including "Want to Visit" and "Visited" as well as "Browse" for a new restaurant.

#### Wiki page https://github.com/davezig/favorEats/wiki

#### Live production website http://favoreats-g12.herokuapp.com/



## Discussion of technologies used
### Modules
- http-errors
- express
- path
- cookie-parser
- morgan
- express-session
- connect-session-sequelize
---------------------------------
- JavaScript
- HTML
- CSS
- Pug
- Express

-----------------------------------

* Notable Features:
1. User authorization implemented for all routes with session auth. If a user is not logged in, they are unable to access any of the /restaurants routes and they will not be able to reach the home page. 
2. Comments and Ratings: a logged-in user can navigate to a specific restaurant page by clicking on the link or image, which takes them to the /restaurants/:id route. Here the restaurant info is displayed, including an average rating displayed in stars. The user can comment and rate the restaurant, which all gets stored in the database while also updating to the page immediately. 

*  Challenges Faced: 
1. Incorporating the fetch API presented us with some initial challenges; we struggled in the beginning to connect the front-end request with our back-end routes. After a lot of research and debugging, however, we were able to get the request fully functional, which was very rewarding. 
2. Querying the database correctly was a challenge at first due to dealing with multiple joins tables in our database. We figured out a way to alias one of the joins tables, which allowed us to query for both 'visited restaurants' and 'want to visit restaurants' at the same time. We ended up utilizing this strategy for many other queries, including the individual pages for the restaurants. 

Notable Code: 
Fetch request for removing a visited restaurant from a user's page. 

```
const removeVisitedButton = document.querySelectorAll(".remove-visited-button");
const visitedRestaurantInfo = document.querySelectorAll(".visited-restaurant");
document.addEventListener("DOMContentLoaded", async (event) => {
  removeVisitedButton.forEach((button) => {
    button.addEventListener("click", async (e) => {
      // e.preventDefault();
      const body = { restaurantId: e.target.id };
      console.log("target", e.target.id);
      // addVisitedButton.classList.add("hidden");
      button.classList.add("hidden");
      console.log("hello");
      visitedRestaurantInfo.forEach((info) => {
        // if(info.id === e.target.id)
        //  info.classList.add("hidden")
        if (e.target.id == info.id) info.innerHTML = "";
      });
      try {
        const res = await fetch("/restaurants/visited/delete", {
          method: "DELETE",
          body: JSON.stringify(body),
          headers: {
            "Content-type": "application/json",
          },
        });
        console.log("-------");
        if (!res.ok) {
          throw res;
        }
        // window.location.href = '/'
        const json = await res.json();
        console.log(json);
      } catch (err) {
        console.log(err);
      }
    });
  });
});
```