Welcome to the Pseudo-classes wiki!
Form
input-class/id : focus{
}//when we click on that input field.
input-class/id : focus:required{
}//when we click on the required input field.
input-class/id : disabled{
cursor:not-allowed
}//when we click on the disabled input field.
input-class/id : hover{
}
-------------------------
article > p:nth-of-type(2) {}
//select nth element inside the parent element.
article > p:nth-last-of-type(2) {}
//select last nth element inside the parent element.
article > p:first-of-type(2) {}
//select first element inside the parent element.
article > p:last-of-type(2) {}
//select last element inside the parent element.
article > p:last-child {}
//select para which is last child inside the article.
article > p:nth-child(2) {}
//select para which is nth child inside the article.
article > p:nth-last-child(2) {}
//select para which is nth last child inside the article.