Hello Everyone! Whether you are from the ends of the Earth or just another Positronic Panther ready to get started with Nease Robotic's c++ FRC Custom Class. This class is loaded with functions that will make your day easier and hey if you are looking to see a real world example of how FIRST's WPILib functions work you have come to the right place! So without further ado here you go: 


So to start off we need a function to drive, WPILib C++ provides us with the function:

`TankDrive()`

since that function is not so hard to code we have our own shell function:

`void drive(double Lval, double Rval)`

Just call the "drive()" function and point it to your WillPower object and it should run! (For Example if I have a WillPower object named will I would run will.drive(<parameter>,<parameter>)).

