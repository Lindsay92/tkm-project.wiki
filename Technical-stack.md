## What is a technical stack?
A technical stack is a collection of tools, frameworks or programming languages which help to develop, to deliver or to maintain a project.

**_Front-end_**

* HTML (HyperText Markup Language)
* CSS (Cascading Style Sheets)
* Bootstrap (CSS framework)
* JavaScript

I use these front-end technical stacks because:

1. HTML is a language that is used to structure a web page and its content. That is the STRUCTURE.

* _HyperText_: refers that documents are linked together using what's called a hyperlinks. This is the fundation of the web.
* _Markup Language_: refers the code that we write in order to create the docuements.

2. CSS is a stylesheet language used to describe the presentation of a document written in HTML. That is the STYLE.
It describes how elements should be rendered on screen, on paper, in speech or on other media.

3. Bootstrap is a free, open source, front-end development framework for the creation of websites and web apps. Bootstrap is also interesting in building responsive pages with a grid with 12 columns and 6 breakpoints.

4. JavaScript is an object-oriented programming language usually used to create dynamic and interactive web content. That is the INTERACTIVE.

DOM (Document object model): to understand, represents and interface with the web page. Tree structure which represents the hierarchical nature of the structure of a web page.

* _Document_ is what the browser uses to understand the web page as a whole.
* _Object_ means each element is represented by an object which is a way the browser uses to understand the structure created by elements on a web page.
* _Model_ is the representation of the structure, of the real thing.

**_Back-end_** 

Spring is an open source framework for building and defining the infrastructure of a Java application, which it facilitates development and testing.

Spring makes programming Java quicker, easier, and safer for everybody. Spring’s focus on speed, simplicity, and productivity has made it the world's most popular Java framework.

A framework is a large body of predefined code to which developers can add code to solve a problem in a specific domain. There are many popular Java frameworks including Java Server Faces (JSF), Maven, Hibernate, Struts, and Spring.

**_Framework_**

The framework Vue.js (version 3) is a JavaScript framework for building user interfaces.
It builds on top of standard HTML, CSS, and JavaScript and provides a declarative and component-based programming model that helps to develop user interfaces.

Vue.js =>

**Component**: means it is independant from others components and easy to be reused.

**2 core features of Vue**:
* Declarative Rendering: Vue extends standard HTML with a template syntax that allows us to declaratively describe HTML output based on JavaScript state.
* Reactivity: Vue automatically tracks JavaScript state changes and efficiently updates the DOM when changes happen.

**Single-File Component**: 
encapsulates the component's logic (JavaScript), template (HTML), and styles (CSS) in a single file.

**2 API styles**: 
* Options API
With Options API, we define a component's logic using an object of options such as data, methods, and mounted. Properties defined by options are exposed on this inside functions.

* Composition API
With Composition API, we define a component's logic using imported API functions. In SFCs, Composition API is typically used with <script setup>. The setup attribute is a hint that makes Vue perform compile-time transforms that allow us to use Composition API with less boilerplate.

Careful: API no REST

However, for my project, I use the first one because is centered around the concept of a "component instance", which typically aligns better with a class-based mental model for users coming from OOP language backgrounds.