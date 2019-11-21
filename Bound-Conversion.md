Sk-NBeeT 2.8.0 brought a new bound system. With this new system, old bounds saved to variables will no longer work, and will need to be converted.   
Here are a few simple steps and examples on how to convert your bounds to the new bound system.

## Conversion type 1 (saving bound IDs)
To start off with, bounds now use an ID system. You no longer need to save the bound object to a variable, you can save the bound's ID.

For the sake of this example, lets say you currently saved the your bounds with this format:   
`{bounds::%uuid of player%::bound::nameOfBound}`   
Let's pretend each player has a handful of bounds, well here is a simple conversion technique:   
```vb

command /convert:
    trigger:
        # We are going to loop all offline players, to make sure we get everyone's saved bounds
        loop offline players:
            # We are also going to loop the bounds for each player
            loop {bounds::%uuid of loop-offline player%::bound::*}:
                # Here we are going to create an ID, we are using the format of uuid and the loop-index (which is the name of the variable)
                # ex: ...::bound::home}, the index = home
                set {_id} to "%uuid of loop-offline player%.%loop-index-2%"

                # Now we shall convert the old bound to a new bound with this ID
                convert bound {bounds::%uuid of loop-offline player%::bound::%loop-index-2%} to new bound with id {_id} #

                # Now, let's save this ID back into our variable
                set {bounds::%uuid of loop-offline player%::bound::%loop-index-2%} to {_id}
```
This will create a new bound object with ID from the old bound, and save that ID into the existing variable (thus overriding it)


## Conversion type 2 (saving bound objects)
Some expressions/events call for a bound object itself, not just the ID, you can still use the `bound from id %string%` expression to get the bound from IDs, but if you want to simplify your saving, you can convert your old bounds into new bound objects.   
We do almost the same as conversion type 1, but rather than saving the ID back into the variable, we save the bound object back into the variable.   
```vb
command /convert:
    trigger:
        # We are going to loop all offline players, to make sure we get everyone's saved bounds
        loop offline players:
            # We are also going to loop the bounds for each player
            loop {bounds::%uuid of loop-offline player%::bound::*}:
                # Here we are going to create an ID, we are using the format of uuid and the loop-index (which is the name of the variable)
                # ex: ...::bound::home}, the index = home
                set {_id} to "%uuid of loop-offline player%.%loop-index-2%"

                # Now we shall convert the old bound to a new bound with this ID
                convert bound {bounds::%uuid of loop-offline player%::bound::%loop-index-2%} to new bound with id {_id}

                # Now, let's save the bound of this ID back into our variable
                set {bounds::%uuid of loop-offline player%::bound::%loop-index-2%} to bound from id {_id}
```

### Special Note:
When you save a bound into a variable, if you delete said variable, the bound itself will not be deleted, you will still need to delete the bound itself using the delete bound effect.