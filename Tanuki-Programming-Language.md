Tanuki is a programming language that is available in MCC, source files have the `.tnk` file extension.
# Example Code
	GLOBAL_CONSTANT_A = 21;                                               // Global constant with value of 21
	GLOBAL_CONSTANT_B = GLOBAL_CONSTANT_A * 2;                            // Global constant with value of 42
	
	myFnA = (@u(8) a, @u(8) b; @u(8)) a +% b;                             // Create a function that takes two unsigned 8-bit integers and rapping adds them.
	                                                                      // Returns the result as another unsigned 8-bit integer.
	                                                                      // The function pointer is then assigned to myFnA.
	
	myFnB = (@u(8) function_parameter_a, @u(8) function_parameter_b, @u(8) function_parameter_c; @u(8)) {
		@u(8) my_var = myFnA(function_parameter_a, function_parameter_b); // Call myFnA and assign the result to my_var.
		my_var -% function_parameter_c                                    // Wrapping subtract function_parameter_c from my_var and return the result.
	}