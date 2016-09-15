# Coding practices

This is a collection of coding rules that will help our code stay clean and maintainable.

We most likely will not be writing **ANY** Javadoc for this application. 

Strict adherence to these rules is expected.  

## No Javadoc???

Yes, no Javadoc in this application. We will write our code such that anyone reading any part of it will understand what each part is doing, without having to ask you WTF is this doing? simple right? Probably not, but we will try, try and try again until it is just right.  

## Source file basics

All Java files are to be named with the case-sensitive class name they contain and have the .java extension (duh). 

All html files are to be named with an all lowercase name and must have the .html extension. They must att have the <!DOCTYPE html> directive.

## Formating

### Braces

This is how we format braces:

In classes - 

```java
ClassName{

}
```

In methods - 

```java
demonstrateMethodBraces(){

}
```

### Indentation

Use tabs not spaces. Each time a new block is created, child statements for that block must start on the next line, with a single tab space from the parent, observe -

```java
class IndentationDemo{
    public static void main(String[] args){
        for(String arg: args){
           System.out.println("Indendation Demostration complete!");
        }
    }
} 
```

### One statement per line

Each statement must start on a new line. 

