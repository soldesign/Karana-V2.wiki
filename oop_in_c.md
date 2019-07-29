
# OOP concepts in C
Let's have a quick look at how some OOP concepts can be implemented in the C language:

**VMT** (Virtual Method Table) - In every OOP language, this table holds the methods of a class. In C, we model it as a struct containing function pointers.
```c
struct Class_A_VMT {
	ret_t (*method_1)(struct Class_A *_this, arg_t arg_1, ...);
	...
	...
	...
};
```
**Classes** - Classes have methods and attributes, and can be represented in C by structs. The methods of the class would be embedded in a VMT struct, and
the class instance holds a pointer to the VMT.

```c
struct Class_A {
	const struct Class_A_VMT *vmt;
	attr_t attr_1;
	...
	...
	...
};
```
**Methods** - Calling a method of a class is as simple as dereferencing it's instance VMT pointer and calling the corresponding function pointer. Note that, since in the called function has no idea
of the context where it's been called from, a pointer to the instance itself has to be passed to the function:

```c
struct Class_A class_a;
...

ret_t retval = class_a.vmt->method_1(&class_a, arg_1, ...);
```
For convenience, public wrappers corresponding to the class' methods are created:

```c
ret_t Class_A_method_1(struct Class_A *_this, arg_t arg_1, ...)
{
	return _this->vmt->method_1(_this, arg_1, ...);
}
```
**Construction** - The construction of an instance of a class consists of setting up the VMT and performing eventual initialization routines.

```c
ret_t *method_1_implementation(struct Class_A *_this, arg_t arg_1, ...);
...

ret_t Class_A_construct(struct Class_A *_this, arg_t init_arg_1, ...)
{
	ret_t retval;
	static const struct Class_A_VMT class_a_vmt = {
		.method_1 = &method_1_implementation,
		...
	}
	_this->vmt = &class_a_vmt;
	...

	return retval;
}
```

**Inheritance** - Inheritance is achieved by including the inherited class as **the first variable** in the inheriting class;

```c
struct Class_B {
	struct Class_A _super;
	attr_t attr_2;
	...
	...
	...
};
```
Because the inherited class instance is the first variable in the inheriting class instance, they both have the same memory address. Therefore, casting an instance between the two classes is reduced to casting a pointer to the specific instance. In the constructor of the inheriting class, the inherited class constructor has to be called first. Then, if needed, the VMT can be overridden.

```c
ret_t method_1_override(struct Class_A *_this, arg_t arg_1, ...)
{
	ret_t retval;
	struct Class_B *_this_as_B = (struct Class_B*) _this;	// we know we're dealing with Class_B
	...
	// Do things with Class_B
	...

	return retval;
}

ret_t Class_B_construct(struct Class_B *_this, arg_t init_arg_1, ...)
{
	ret_t retval;
	...

	struct Class_A *_this_as_A = (struct Class_A*) _this;
	retval = Class_A_construct(_this_as_A, init_arg_1, ...);
	...

	static const struct Class_A_VMT class_b_vmt = {
		.method_1 = &method_1_override,
		...
	}
	_this_as_A->vmt = &class_b_vmt;
	...

	return retval;
}
```
Calling the overridden methods can now be done by calling the method wrappers of the inherited class, since they will call in turn the functions within the overridden VMT. This is ultimately the scope of writing OOP code.

```c
ret_t retval;
struct Class_B class_b;
...

retval = Class_B_construct(&class_b, init_arg_1, ...);
...

retval = Class_A_method_1((struct Class_A*)&class_b, arg_1, ...);
...

```