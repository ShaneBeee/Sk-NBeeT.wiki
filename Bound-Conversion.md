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