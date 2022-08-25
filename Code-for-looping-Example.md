Add the following to create a new route with some JSON data:

```javascript
router.get("/dogs", (req, res) => {
    var dogJson = [
      { name: "Fido", breed: "Border Terrier", childFriendly: true },
      { name: "Butch", breed: "Poodle", childFriendly: true },
      { name: "Patch", breed: "Poodle", childFriendly: false }
    ];

    return res.render("dogs-loop", {
      title: "Looping Data with EJS",
      dogs: dogJson
    });
  });
```

