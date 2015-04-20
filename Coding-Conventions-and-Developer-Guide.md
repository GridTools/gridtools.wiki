# Coding Conventions

## Naming Conventions

* The object member names are lowercase, start with 'm_' and each word is split with an underscore (m_class_member)
* The static object member names are lowercase, start with 's_' and each word is split with an underscore (s_static_member)
* The object names are lowercase and and each word is split with an underscore (class_name)
* The template arguments have the first letter of each word capitalized, no underscores (TemplateArgument)
* The local variables are lowercase and the words are separated by underscores (same as for object names, well, it's not easy mistake them)
* The typedef names are lowercase, words separated by underscores, and they end with _t (some_def_t)
* The class methods and all the functions follow the same convention: lowercase, words separated by underscores
    enum types follow the convention of the object names, but are defined inside the enumtype namespace (enumtype::some_id)

## C++
### Pointers
* Use references whenever possible (instead of pointers), i.e. when assignment happens at initialization time and the reference does not change over time.
* Always assert pointer before using them
```C++
assert(ptr);
ptr->xx();
```
* Try to use RAII, i.e. use smart pointers for non performance critical sections:
```C++
boost::shared_ptr<MyClass> ptr = boost::make_shared<MyClass>();
```
* Use delete[] for freeing array of pointers.
## metaprograms
* Every type passed as a template argument is checked (asserted). This increase both safety and readability (from trait that checks the type we infer its function)
```C++
template<
    typename MssArray, 
    typename Coords, 
    typename MssLocalDomainArray, 
    enumtype::backend BackendId, 
    enumtype::strategy StrategyId
>
struct mss_functor
{
    BOOST_STATIC_ASSERT((
        is_sequence_of<
            MssLocalDomainArray, 
            is_mss_local_domain
        >::value));
    BOOST_STATIC_ASSERT((
        is_meta_array_of<MssArray, is_mss_descriptor>::value
    ));
    BOOST_STATIC_ASSERT((is_coordinates<Coords>::value));
    ....
}
```
* Avoid "Blob" anti-pattern (see Chapter 2.2 of Book C++ Template Metaprogramming from David Abrahams), 
where one metafunction computes multiple output. It decreases readability. For example in the following example, 
run_functor_traits is a blob anti-pattern
```C++
template<typename run_functor_derived>
class run_functor
{
   typedef typename run_functor_traits<run_functor_derived>::
       execute_policy execute_policy_t;
   typedef typename run_functor_traits<run_functor_derived>::
       arguments arguments_t;
   typedef typename run_functor_traits<run_functor_derived>::
       local_domain local_domain_t;
}
```
Replace it by single output type patterns:
```C++
template<typename run_functor_derived>
class run_functor
{
   typedef typename run_functor_arguments<run_functor_derived>::type 
      arguments_t;
   typedef typename run_functor_local_domain<run_functor_derived>::type 
      local_domain_t;
}
```
# Developer's Guide

## Git & Code Review

* Create one branch per functionality. Avoid personal branches that mix multiple functionality and keep growing. 
* Always merge and close a branch after a pull request is completed (do not continue developing in the branch)
* Do not create branches from branches, always branch from master

