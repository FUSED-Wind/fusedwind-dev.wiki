Thoughts

	1 So people here are committed to use OpenMDAO
		- Primarily for the connecting frame works
	2 We have decided to have helper functions for explicitly defining connections
	3 WindIO is a set of interfaces that can be defined and that objects should conform to
		3.1 IDEA: WindIO defines variable names
			3.1.1 IDEA: Some common variables can be standardized
			3.1.2 IDEA: What about model specific variables - They can be added to user defined interfaces
		3.2 IDEA: An interface pulls in variables definitions from the list of names
			3.2.1 IDEA: Some standard interfaces are defined for typical models
			3.2.2 IDEA: Users can define custom interfaces
			3.2.3 IDEA: Custom interface can import User defined interfaces
		3.3 IDEA: Does there need to be methods to check consistency?
		3.4 IDEA: WindIO is based on Yaml
			3.4.1 IDEA: The data for a problem is stored within Yaml
			3.4.2 IDEA: Are variables defined with Yaml?
			3.4.3 IDEA: Are interfaces defined with Yaml?
	- I question how we can achieve the interface functionality
		- It is not native to python so it seems fused-wind will be another layer between OpenMDAO
		- In python the interface is defined by how objects interact
		- A component can pull in a Yaml file and all the IO attributes are created ( add_params and add_outputs )

Work-flow example (typical OpenMDAO script):

	A = Model_A_v1|2( ... )
	B = Model_B_v1|2( ... )

	add_to_work_flow( A )
	add_to_work_flow( B )

	connect_IO( A, B )

	set_up_work_flow()

	work_flow.run()

Work-flow example (implicit execution):

	A = Model_A_v1|2( ... )
	B = Model_B_v1|2( ... )

	B.set_inputs(A)

	B.run()

Component example (with interface):

	from fused_wind import implement_interface, interface_file_A

	interface_file_A_custom = """
			- import interface_file_A
			- custom_io_spec
		"""

	class Model_A_v1( ... ):

		def __init__( config_dictionary ):

			# This defines a set of add params etc.
			implement_interface( interface_file_A_custom )

Config dictionary:

	A config dictionary defines structured data in the following format:
			config_dict[type][instance_of_type][member_of_type] = data
		where
			type is a key where the member is a dictionary, and each object of that nested dictionary will always have the same key. This is defined!
			instance_of_type is a custom user defined key-name that allows multiple types to be stored in a dictionary
			member_of_type is a defined set of keys that refer to the data contained within the type
		A config dictionary can be represented 3 ways:
			1) fully populated with 3 nested dictionaries (i.e. config_dict)
			2) flat is a single level dictionary where the keys are composed from the three keys
			3) vector where the data is stored in one big vector and a special order of keys define where in the vector the data is
		There are methods for different conversions
			config_dict <-> flat_dictionary
			config_dict <-> vector
			flat_dictionary <-> vector (conversion given config_dict)

Component example (with config_dictionary):

	from fused_wind import implement_interface, config_dictionary_A

	config_dictionary_static = config_dictionary_A
	config_dictionary_static[custom_keys] = custom_data

	class Model_A_v1( ... ):

		def __init__( config_dictionary_dynamic ):

			# For some problems the variables are not static and depend on configuration that is given by the top level script
			implement_configuration( config_dictionary_dynamic )
			
			# otherwise some objects have well defined output's 
			implement_configuration( config_dictionary_static )