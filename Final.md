### [Pen 1](http://codepen.io/manikoth/pen/17a97a05ff18f13b73d7463c9f1c3dc8/)

#### Goals
1. Improve UX by dynamically showing the number of thumbnails for "Cats" and "Cage"
2. Store number of thumbnails in variables

#### References 
* [text()](http://jqapi.com/#p=text) 
* [length](http://jqapi.com/#p=length)

***

### [Pen 2](http://codepen.io/manikoth/pen/cb6175c51c1e0b81861a243941857bc8/)

#### Goals

1. In the future, course registrations caps may vary by course or quarter. 
2. Improve UX by dynamically showing indicators of course caps and start of waitlist. 

#### Hints
* Find total/max number of students for each course list
* Loop through total/max number of students for each course list
* _if_ more than 5/10/15 students, add class of 'waitlist'
* Hint, start counting at zero
* Write a loop for each course 

#### References 
* [length](http://jqapi.com/#p=length)
* [addClass()](http://jqapi.com/#p=addClass) 
* [eq()](http://jqapi.com/#p=eq)
* [Example Pen](http://codepen.io/manikoth/pen/vndFJ/)

***

## [Pen 3](http://codepen.io/manikoth/pen/46ffec9b0e0424bbd576fbbbe0944734/)

#### Goals
1. Improve UX and interactions with Canvas, EagleNet, & MyEWU by creating customized _objects_ to retrieve only pertinent info. 
2. Create an _object_ named _student_
3. _Append_ student data from _object_, e.g. "Student A"
4. _If_ "Libary Overdue" is keyword _true_, _alert_ a message

#### Data for Object
`// names: 'Weezy f. Baby', 'Drizzy Drake'`
`// major: 'Stunting', 'Getting Money'`
`// overdue: false, true`

#### Hints
* to clear data before appending more: $('.name span, .major span').text(''); 

#### References
* [append()](http://jqapi.com/#p=append)
* [Objects & Arrays Pt. 1/2](https://github.com/vcd/378/wiki/WK-10:-A)
* [Objects & Arrays Pt. 2/2](https://github.com/vcd/378/wiki/WK-10-:-B)