# Pointer and Value Receivers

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
