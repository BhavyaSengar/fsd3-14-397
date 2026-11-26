# Frontend - Backend
1. create project folder(lab7)
2. create frontend and backend folder within the project folder
3. open terminal and split it two
4. open frontend on the left side of the terminal
5.open backend to the right of the terminal
6. In Backend
      a. initialize backend by `npm init -y`
      b. install nodemon by `npm i nodemon`
      c. open package.json from backend, update `type to module` and script
      d. create app.js 
7. in frontend
      a. npm create vite@latest
      b. enter . as project name
      c. select framework as react from arrow key
      d. select variant as javascript from arrow key
      e. select esList for linting from arrow key 
      f. select install and start the frontend


## Components
1. simple js functions return html directory
2. it must starts with capital letter
3. it should be treated as html tag
4. it must be closed


## Object Destructor
Does not depend on order.
If property is not available then it is initilized bith NULL.

Any Components includes Styles
1. External CSS = create style in index.css and use in component
2. Internal CSS = create property as object like
const qtyStyle = {
    fontSize:"1rem",
    color:"blue",
    textAlign:"center",
    backgroundColor:"Yellow",
    padding:"10px"
  }
  then apply with style attribute and pass the object
3. Inline CSS = in this method we use two curly brackets with style attribute. All the CSS property must be single word. For example - text-align becomes textAlign (camelCase)
rafce - arrow
rfce - function