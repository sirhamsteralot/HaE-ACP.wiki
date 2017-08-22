Here im going to walk you through on how to set up this wrapper for use in your script

## Step 1, Downloading:
Download either the source from git or grab the latest one from the releases and paste/ put it in your project somehow.

## Step 2, Instanciating the script in your code:
To Instanciate the script make a new variable like this
`ACPWrapper myWrapper;`

then in the Program constructor instanciate it with one of the [Constructor overloads](https://github.com/sirhamsteralot/HaE-ACP/wiki/Constructors)

## Step 3, Setting up the main function
Take a look at the [Main function](https://github.com/sirhamsteralot/HaE-ACP/wiki/the-Main-function)'s documentation for this one and then make sure to pass it the argument directly from the PB Main() like this:

    void Main(string argument) {
      long senderId;
      string[] msg;

      msg = myWrapper.Main(argument, out senderId);
    }

after setting that up and making sure it gets run each tick (with an empty argument!!!) you are ready to go :)
make sure to look at the other [functions](https://github.com/sirhamsteralot/HaE-ACP/wiki/Functions) on the wiki to see how to send a message  :)

