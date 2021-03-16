If you only have a smartphone, or no permission to install anything on the available PC, or even if you only want to give a look but are also certain you are not going to write any code, then reaching some TALight services from the browser migh actually be the best option for you to start with. In practice, throught the browser you will access a client in the cloud that will connect to our web service server `wss://talight.tk/tutorial`.

## How to access a repl TALight client in the cloud supporting your preferred programming language

Choose your preferred programming language from the following list. If it is missing, ask us to add it if you are willing to interact also by writing some code, or choose any item in the list if a direct interaction with no coding is all what you or your students might be interested into.

1. [python](https://repl.it/@RomeoRizziUniVR/rtalpython#README.txt)
2. [cpp](https://repl.it/@RomeoRizziUniVR/rtalcpp#README.txt)
3. [c](https://repl.it/@RomeoRizziUniVR/rtalc#README.txt)

## What to do once you are on the rtal repl for your preferred programming language?

Open the shell and from command line request TAlight's services trough the command `rtal` as shown in those examples:

```bash
./rtal -s wss://talight.tk/tutorial help 
./rtal -s wss://talight.tk/tutorial list 
./rtal -s wss://talight.tk/tutorial list sum -v 
./rtal -s wss://talight.tk/tutorial connect --help 
./rtal -s wss://talight.tk/tutorial connect sum -a page=sum_and_difference help 
./rtal -s wss://talight.tk/tutorial connect sum free_sum
```

