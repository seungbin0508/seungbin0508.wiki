# Language Features

## Variadic Functions

>A variadic function is a function that accepts a variable number of arguments. In Golang, it is possible to pass a varying number of arguments of the same type as referenced in the function signature. To declare a variadic function, the type of the final parameter is preceded by an ellipsis, "...", which shows that the function may be called with any number of arguments of this type. This type of function is useful when you don't know the number of arguments you are passing to the function, the best example is built-in Println function of the fmt package which is a variadic function. --<cite>https://www.golangprograms.com/go-language/variadic-functions.html</cite>


# Trouble Shootings

## Pointer and Value Receivers

While reading [Data Structures & Algorithms In Go](https://books.google.co.kr/books?id=Uze2xQEACAAJ&dq=Data+Structures+and+Algorithms+In+Go&hl=ko&sa=X&redir_esc=y) chapter 4, the author showed a tutorial of implementing Set structure in Go using Map.

```Go
type Set map[interface{}]bool

func (s *Set) Add(key interface{}) {
	(*s)[key] = true
}

func (s *Set) Remove(key interface{}) {
	delete(*s, key)
}
```

In the code above, I got confused since `*s` in Remove receiver throw value of a Set instance not its pointer.
As the name suggest, `delete()` seems to mutate the instance some how. Then why is it passing the value?

[Go official FAQ: Why are maps, slices, and channels references while arrays are values?](https://go.dev/doc/faq#references)

The answer is simple: map itself in Go is pointer.

Thus below code works fine as well

```Go
type Set map[interface{}]bool

func (s Set) Add(key interface{}) {
	(s)[key] = true
}

func (s Set) Remove(key interface{}) {
	delete(s, key)
}
```
