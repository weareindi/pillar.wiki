## Usage

### Templates
All pattern templates belong in the `/library/patterns` directory (Page templates belong in `/library/pages`)

All template files should be named `template.twig`

There are no restrictions on directory name or depth.  
eg. `library/patterns/an/example/pattern/name`

You are free to use any structure that works for you.  
My personal preference for my top level pattern directories are:

```
/library/patterns/common/
/library/patterns/elements/
/library/patterns/components/
/library/patterns/sections/
```

By default your patterns will display in Pillar in alphabetical order.  
You can change the order of the top level pattern directories in the Pillar .env file.
eg. `ORDER=elements|components`

You can hide top level pattern directories from Pillar in the Pillar .env file.  
eg. `HIDDEN=common`  
Multiple directories can be defined.  
eg. `HIDDEN=common|another|directory`

### Data
Rather than embed data directly into your `template.twig` files, you can use an external JSON file.  
Simply create a `data.json` file in your pattern template directory.  
Any `key`/`value` pairs defined in the `data.json` file become available to the template.

**data.json:**
```
{
    "key": "value",
    "anotherkey": {
        "childkey": "childvalue",
        "anotherchildkey": "anotherchildvalue"
    }
}
```

**template.twig:**
```
<div class="{{ key }}">
    <span>{{ anotherkey.childkey }}</span>
    <span>{{ anotherkey.anotherchildkey }}</span>
</div>
```

**output:**
```
<div class="value">
    <span>childvalue</span>
    <span>anotherchildvalue</span>
</div>
```

### Alternative Data
There are often times when you would like to use a single template file but with multiple sets of data.
All you need to do is create an `alt` directory within your pattern directory. Then create a directory for the alternative data set.

An example pattern folder with alternative data sets.
```
// Default
/library/patterns/components/logo/template.twig
/library/patterns/components/logo/data.json

// Alt Data Sets
/library/patterns/components/logo/alt/blue/data.json
/library/patterns/components/logo/alt/green/data.json
```

**template.twig**
```
<span class="logo {{ classes }}">
    <span class="logo__icon"></span>
    <span class="logo__text">
        <span class="hidden-but-relevant">{{ text }}</span>
    </span>
</span>
```

**data.json**
```
{
    "classes": "logo--original",
    "text": "Pillar"
}
```

**alt/blue/data.json**
```
{
    "classes": "logo--blue"
}
```

**alt/green/data.json**
```
{
    "classes": "logo--green"
}
```

The cool thing with Pillar is the way it handles alternative data.json files. Rather than having to completely re-write the data.json in it's entirity. The alternative data.json gets merged with the parent and overwrites any keys with the same name.

For example; the above *alt/blue/data.json* becomes the following in the Pillar view.
```
{
    "classes": "logo--blue",
    "text": "Pillar"
}
```
The `text` key didn't need to change from the parent, so we didn't include it.  
The `classes` key however was included so it replaced the parents value `logo--original` with `logo--blue`.