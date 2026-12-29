## Variables

A *variable* is a **"named container"** for a particular set of bits 
representing a value of a given data type. We call the association between a 
name and its value a *binding*. The part of the program where we can use that 
variable is its *scope*.

A variable's name is called an *identifier*. JavaScript is **case
sensitive**, so `itemCount` and `ItemCount` are two different names.

### ASCII variables

```text
[A-Za-z_$][A-Za-z0-9_$]*
```

### Unicode variables

```text
[\p{ID_Start}_$][\p{ID_Continue}$]*
```

By convention, we use **camelCase** for names made up of several words.

### Declaration and initialization


