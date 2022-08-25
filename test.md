Add the following to create a new view template of main.ejs

``` javascript
<%- include('head') %>
<div class="container">
    <h1><%= headingOne  %></h1>
    <p><%= message %></p>
</div>
<%- include('footer'); %>
```

Create a new route in the router.js file with:

```javascript
router.get("/main", (req, res) => {
  return res.render("main", {
    title: "EJS Example from Parts",
    message: "Hello Template built in parts",
    showMsg: true,
    headingOne: "Page made from parts",
  });
});

```