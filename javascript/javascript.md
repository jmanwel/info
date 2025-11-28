### ?? vs ||
The main difference between ?? and || is how they handle falsy values. 
?? only considers null and undefined as nullish, while || considers any falsy value as potentially false. 
In summary, use the nullish coalescing operator ?? when:
you specifically want to handle null or undefined
and use the logical OR operator || when: 
you want to handle any falsy value (including null and undefined).

### Generate crypto string 
```<javascript>
crypto.randomBytes(32).toString("hex")
```
### hasownproperty
Object.prototype.hasOwnProperty() - JavaScript | MDN
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty