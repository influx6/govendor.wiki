
# [Govendor](https://github.com/kardianos/govendor) Cheat Sheet

This document provides as much as possible an extensively lists of quick reference to using govendor to manage vendoring within the package and helps you to remove all the fluffs while using the full power of govendor.


----------


### Setting up Govendor with a new Go project

```bash
govendor init
```

### Add all import parts into Govendor
 
 Using the `+external`, govendor searches for all external projects, adding them and their corresponding dependencies into the govendor vendor json lists.
	
```bash
govendor add +external
```

### Update all dependencies

```bash
govendor update +v
```

### List all dependencies

```bash
govendor list
```

### Remove all

```bash
govendor remove +v
```

### Add a package to your govendor list

```bash
govendor add github.com/ardanlabs/kit
```
 
### Add a package to your list and its dependencies

```bash
govendor add github.com/ardanlabs/kit/...
```

### Update a single dependency

```bash
govendor update github.com/ardanlabs/kit

```

