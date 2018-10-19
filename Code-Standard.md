**Introduction: **

We will be using our personal standards, since most of us work similarly. The standard is going to be simple and concrete.  

**Comments**

a) Comments on blocks: A brief description of the what it does, which and what types of variables it would use/receive. The comments are going to be located at the beginning of the block.
Example:
“ /* The following function takes the two integers a and b and finds the nearest distance between two points */
    function pythagorean (a ,b){
     return  sqrt(a**2 + b**2)
};”

b) Comments of line: Located at the right side of the same line, each commentary must have a capital letter which indicates its category: D for description , W for work in progress, V for validation, C regular commentary. 
Example:
“//Express pre-requirements 
const express = require('express');
const app = express();
const port = 3000;”


**Declarations**

a) Declaration of local variables: The variables will not have capital letters (with exceptions such as: Names of dependencies’ reserved variables), they will have significative names, blankspaces are substituted by a lower dash, no longer than twelve letters.
Example:
“const express = require('express');
const app = express();
const port = 3000;”

b) Declaration of class members and interfaces: each class is separated  with sections, with significative names,  mainly used on css for style and positioning. 
Example:
    “/*Template basico*/
.fondo{
  background-color: purple;
}
/*Template login*/
.fcenter{
  margin-top: 10%;
}
.logbox{
  background-color: white;
  border-radius: 5px;
}”

**Sentences**

The sentences will have a standard form. 
Example:
“If (condition):
    d++;
else:
    b++;”

**Spacing**

a) Blank lines: We will omit the use of blank spaces on single variables using the dash symbol between words.
Example: 
        “int tree-a;”

b) Spacing Between therms: We will use a space between operators and values. 
Example:
        “a = b + c”
**Coding Examples**
    Example:

   `> <body class="fondo fcenter">`
`>   <div class="container" align="center">`
`>       <div class="col-md-4">`
`>         <h1 style="color:white;">Welcome<br>to<br>UPY Survey</h1>`
`>       </div>`
`>       <div class="col-md-4 logbox">`
`>         <div><h2>Login:</h2></div>`
`>         <form action="post" align="left">`
`>             <div class="form-group">`
`>               <label for="exampleInputEmail1">Institutional Email</label>`
`>               <input type="email" class="form-control" id="exampleInputEmail1" aria-describedby="emailHelp" placeholder="Enter email">`
`>             </div>`
`>             <div class="form-group">`
`>               <label for="exampleInputPassword1">Password</label>`
`>               <input type="password" class="form-control" id="exampleInputPassword1" placeholder="Password">`
`>             </div>`
`>             <div class="form-group" align="center">`
`>               <button type="submit" class="btn-lg btn-dark">Submit</button>`
`>             </div>`
`>         </form>`
`>       </div>`

`>   </div>`
`> </body>``
