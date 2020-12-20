# Getting started

    1.Direct Activation.
    2.Activating through the CMD.


## Direct Activation: 
Enter the Ex2 class where you press the green arrow-shaped button at the top of the department and a window will open.   
The window will be a login window that needs to be available for id and level number,then the level will run automatically.
```
public static void main(String[] args) {
              SharedLevelBuffer s= new SharedLevelBuffer();
            if(args.length==2){
                try {
                    // java Ex2 208196600 2
                    s.setId(Long.parseLong(args[0]));
                    s.setLevel(Integer.parseInt(args[1]));
                } catch (NumberFormatException e) {
                    e.printStackTrace();
                }
                Thread client = new Thread(new Ex2(s,true));
                client.start();
            }
            Thread client = new Thread(new Ex2());
            client.start();
        }
```