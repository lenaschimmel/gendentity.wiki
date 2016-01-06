# Introduction

_At the [32C3](https://events.ccc.de/congress/2015/wiki/Main_Page), we had two spontanous meetings to advance the Gendentity project. We wanted to focus on something that we could implement, or at least specify, **right now**._

_We came up with some notes, and I'll try to enrich them with some context now._

## Why represent gender in software?

So we focused on gender representation in software. This is not the whole scope of the project, but one important aspect.

When software asks their users for their gender, this may be for several reasons. A lot of users conform to one of the traditional genders "male" or "female", and for them, the reasons might not matter, because it is easier to just answer with one of these options. For people outside that strict binary, the answer might depend on the context, that is, how the data will be used.

## Gender as a complex data structure

There are several ways _(TEXT MISSING)_

So gender is not binary, but it's even more than an enum - more than a fixed set of atomic values. It's a complex data structure, and "_(TEXT MISSING)_

 * Legal gender -> per country
 * pronouns -> per language
 * Title for address -> per language

complex data structure with string representation (json)

# Examples

We tried to write down some data, using JSON representation as a tradeof between human readability and machine readability. We made up / changed the structure on the fly as we were filling in details. This is very preliminary.

## Personal data

URL: `http://gendentity.io/json?mail=DieLenaMaria@gmail.com`


```
{
    "legalgender" : {
        "de":{
            "salutation":"female",
            "civilstatus:"male",
            "socialinsurance":"female"
        }
    },
    "selfidentifiedgender" : {
        "de" : ["Frau","Person","Femme","Transfrau"],
        "en" : ["woman","transwoman"]
    },
    "pronouns" : {
        "de":["sie"],
        "en":["she","they"],
        "it":[]
    }
}
```


## Pronoun list for given Language

URL: `http://gendentity.io/pronouns/en`

```
{
    "structure":{...},
    "pronouns":["she","he","it","they",""]
}
```

## Specific pronouns


### EXAMPLE: en-she

URL: `http://gendentity.io/pronouns/en/she`

```
{
    "subject-pronoun":"she",
    "object-pronoun":"her",
    "possessive-determiner":"her",
    "possessive-pronoun":"hers",
    "reflexive":"herself"
}
```

### EXAMPLE: de-xier 

URL: `http://gendentity.io/pronouns/de/xier`

Modeled after [Anna Hegers Pronoun Post (German)](https://annaheger.wordpress.com/pronomen/transkription/)

```
{
    "personalpronomen":{
    	"nominativ":"xier", 
    	"genitiv":"xies", 
    	"dativ":"xiem", 
    	"akkusativ":"xien"
    }
    "possesivpronomen": {
         "prefix":"xies",
         "postfix": {
                "nominativ":"er",
                "genitiv":"es",
                "dativ":"em",
                "akkusativ":"en"
         }
    },
    "relativprononem":"dier",
    "article":{
            "nominativ":"dier",
            "genitiv":"dies",
            "dativ":"diem",
            "akkusativ":"dien"
    }
}
```

***

_From here on, the notes are less structured, and need more context and cleanup._

***

## Things a developer might want to request from the API
 * legal gender code for payment processing
 * salutation for user: "Hello, ???"
 * pronoun interpolation into sentences: "Cameron updated ??? account"

Easy if there's just one pronoun and it has just one parameter:

```
inperpolatePronouns("Click here to like [possessive-determiner] photo", user.genderForLanguage("en"))
```

If there are (or can be) multiple parameters and multiple pronouns in a sentence, and if we suppurt multiple langugages, and the order of pronouns might change... well...

## Example: $user1 likes $user2's photos

```
"$user1 likes $users2's photo"
"$user1 sagt, dass [personalpronomen-dativ:$user1] $user2's Foto gefällt."

user1 = {er, singular}
user2 = {xier, singular}
photo = {es, numberOfPhotos}
"$user1 sagt zu $user2, dass [personalpronomen-dativ:$user1] [possesivpronomen:$user2,$photo] [accusative??:$photo] gefällt."
```

* self-identified gender for statistics
* out of scope for now: linguistic gender agreement (e.g. gender of adjective modifying the user's name)

## Other needs
* some sort of migration path for old databases