# Basics of Travel

Travel lets you split your Python code into several reusable components.

## Key concepts

### Bag

A single Python package is wrapped in a Bag, which is a folder with a `bag.yml` file.

Each Bag has its own Virtual Environment, where the Python package is installed in development mode. This means that if you activate this Virtual Environment, you can import your package in Python.

Each Virtual Environment has its own requirements.

Your `bag.yml` file will have, for instance, this structure:

```
requirements:
  - pandas==1.4.2
  - PyYAML==0.2.5
```

This means that the Virtual Environment of this Bag will have these two packages installed (and their requirements as well), along with your package in development mode.

### Dependencies between Bags

As already said, Travel can manage several Bags at once.

This is particularly useful when you want to develop two distinct packages that have a lot of code in common, and you want to develop a separate common package. In this case, you can create a common package in a Bag and the others in two other Bags; then, you can simply declare that these two Bags have a dependency on the common Bag.

For instance, let's say you have this structure:

```
> yourproject
  > apis
    > searcher
       bag.yml
    > indexer
       bag.yml
    bag.yml
  > index
     bag.yml
  bag.yml
```

In this case you have a common package, `index`, and two other packages, `searcher` and `indexer` exposing specific functionalities of a index-based module through HTTP APIs.

As you can see, a Bag can just be a containing folder for other Bags (`apis` is containing `searcher` and `indexer`). These Bags, like the one of your main project, are simply empty.

`index/bag.yml`
```
requirements:
  - pandas==1.4.2
```


`indexer/bag.yml`
```
requirements:
  - Flask==2.1.2
  - PyYAML==0.2.5

dependencies:
  - index
```

`searcher/bag.yml`
```
requirements:
  - Flask==2.1.2

dependencies:
  - index
```

As you can see, `searcher` and `indexer` both declare `index` (the name of the Bag) as a dependency. This will instruct Travel to install it in both their Virtual Environments, along with its requirements (`pandas`). 

This is particularly useful to have separate Virtual Environments and thus requirements: for instance, the `searcher` didn't need the `PyYAML`, so you can split the code without worrying about duplication and still have everything in place. Splitting the packages result in better dependency management.

## How to start with a new project

If you want to start a Travel project, please have a look at Travel Plans.

## How to develop with Travel

### Install a new requirement

Simply add your new requirement to your `bag.yml`

```
requirements:
  - pandas==1.4.2
  - PyYAML==0.2.5
  - newpackage==1.2.0
```

and run the setup command from the folder of your Bag:

```
travel setup
```

### Add a new dependency

Simply add your new dependency to your `bag.yml`

```
requirements:
  - pandas==1.4.2
  - PyYAML==0.2.5

dependencies:
  - common
  - newbag
```

and run the setup command from the folder of your Bag:

```
travel setup
```
