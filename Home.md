# Introduction

* Structural framework for make dynamic web apps.
* Data binding, as in {{}}.
* DOM control structures for repeating, showing and hiding DOM fragments.
* Support for forms and form validation.
* Attaching new behavior to DOM elements, such as DOM event handling.
* Grouping of HTML into reusable components.

## Things to include to kickstart AngularJS
```javascript
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
```
```javascript
<html lang="en" ng-app="">
```  
or
```javascript
<div ng-app="">
```  
These are directives to include angularJS as part of the library and read the angular code henceforth  
***

# Practise  
```javascript
<input type = "text" ng-model="name">  
<div> Hello {{name}} </div>  
```
The value placed inside ng-model will be replaced wherever used inside {{ }}.  

```javascript
<input type = "text" ng-model="name">   
<div ng-model="name"></div> 
```

The value placed inside ng-model will be binded with model.  
```javascript
<div ng-init="language='AngularJS'"/>
<div>Your preferred language is <input type="text" ng-model="language">{{language}}</div>
```

We can assign variables like above,remember not to use single quote.  
The ng-init directive is like an initializer.  

```javascript
<div ng-init="myFavLang=[{name:'Javascript',extension:'.js'}, {name:'Python',extension:'.php'}, {name:'C++',extension:'.cpp'}]"/>
<p ng-repeat="language in myFavLang">
	Name of the language : {{language.name}} and extension : {{language.extension}}
</p>
```

ng-repeat acts as for each loop,iterating over a set of elements.

Rest of the examples have been added in the code section.

## Key Notes
* AngularJS was built with the CRUD application in mind.
* Games and GUI editors are examples of applications with intensive and tricky DOM manipulation. These kinds of apps are different from CRUD apps, and as a result are probably not a good fit for AngularJS.
***
## Advantages
* It vastly reduces the amount of JavaScript coding you have to do, and it makes it easier to see what your application does.
* You are freed from low-level DOM manipulation tasks.