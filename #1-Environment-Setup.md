### 1. Create React app

```
$ npx create-react-app redux-blog

Creating a new React app in /redux-blog.

Installing packages. This might take a couple of minutes.
Installing react, react-dom, and react-scripts with cra-template...

yarn add v1.21.1
[1/4] Resolving packages...
[2/4] Fetching packages...

.
.
We suggest that you begin by typing:

  cd redux-blog
  yarn start
```

### 2. Install dependencies

```
$ npm install redux react-redux redux-thunk redux-devtools-extension react-router-dom

+ redux-thunk@2.3.0
+ react-redux@7.2.0
+ redux@4.0.5
+ react-router-dom@5.1.2
+ redux-devtools-extension@2.13.8
added 254 packages from 144 contributors, removed 130 packages, updated 1388 packages and audited 1024818 packages in 149.23s

59 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

### 3. Delete all the boilerplate

```
# move to src and delete all files within
cd src && rm *
```


### 4. Make directories

```
mkdir actions components pages reducers
```

### 5. Bring back index.js, App.js, and index.css

```
touch index.js index.css App.js
```

### 6. Project directory

```
└── src/
    ├── actions/
    ├── components/
    ├── pages/
    ├── reducers/
    ├── App.js
    ├── index.css
    └── index.js
```

### 7. Populate index.css

```css
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

p {
  font-size: 1.1rem;
}

nav {
  display: flex;
  padding: 2rem 0;
  background: #111;
}

nav section {
  width: 100%;
}

nav a {
  font-weight: 700;
  padding: 1rem 1.5rem;
  border-radius: 4px;
}

nav a:first-of-type {
  margin-left: -1.5rem;
}

nav a:hover {
  background: #222;
}

a {
  color: #ea3546;
  text-decoration: none;
}

section {
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
  padding: 0 1.5rem;
}

section h1 {
  font-size: 3rem;
}

.post h2 {
  font-size: 2.5rem;
}

.post-excerpt {
  padding: 1.5rem 0;
  border-bottom: 1px solid #eee;
}

.post-excerpt:first-of-type {
  padding-top: 0;
}

.post-excerpt h2 {
  margin-top: 0;
  font-size: 1.5rem;
}

.comment {
  background: #f0f0f0;
  border-radius: 4px;
  padding: 1rem 1.5rem;
  margin: 1rem 0;
}

.button {
  display: inline-block;
  background: #ea3546;
  color: white;
  border-radius: 4px;
  font-weight: 700;
  padding: 0.75rem 1.5rem;
}
```