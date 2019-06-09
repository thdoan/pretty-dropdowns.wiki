Below are some tips by users like you.

* Add a close button (submitted by [OLSA](https://github.com/OLSA))

![](https://user-images.githubusercontent.com/2437221/53775054-452b0b00-3ef1-11e9-8461-adfc6561c477.jpg)

```
/* css close icon addition */
.prettydropdown.arrow > ul.active > li.selected:before, 
.prettydropdown.arrow > ul.active > li.selected:after {
  position: absolute;
  top: 0px;
  right: 16px;  
  width: 16px;
  height: 16px;
  opacity: 1;  
  content: ' '; 
  width: 2px;  
}

.prettydropdown.arrow > ul.active > li.selected:before {
  transform: rotate(45deg);
}

.prettydropdown.arrow > ul.active > li.selected:after {
  transform: rotate(-45deg);
}

.prettydropdown.arrow > ul.active > li.selected:before, 
.prettydropdown.arrow > ul.active > li.selected:after,
.prettydropdown.arrow > ul.active > li.selected.hover:before, 
.prettydropdown.arrow > ul.active > li.selected.hover:after {  
  background-color: #fff;
}

.prettydropdown.arrow > ul.active > li.selected.nohover:before, 
.prettydropdown.arrow > ul.active > li.selected.nohover:after {  
  background-color: #777;
}
```