The wtg file contains the definition of variables, triggers and the contents of gui triggers. Refer to war3map.wtc for jass code.

Triggers, comments and scripts can be in any order so check the classifier and disregard the order given below.
(it seems all three have the same format so trigger format has been copied for scripts and comments which may be incorrect)

Events, conditions and actions can be in any order so check the classifier and disregard the order given in this document.

Thanks to BogdanW3 for the specification and his hard work on HiveWE!

# Experimental 1.31 WTG format  

	char[4]		magic_number (WTG!)
	int32		format_version
	int32 		game_version
	int32		?
	int32		?
	int32		?
	int32		?
	
	int32		category_count
	int32		deleted_category_count

	for each deleted_category {
		int32		variable_id
	}

	int32		trigger_count
	int32		deleted_trigger_count

	for each deleted_trigger {
		int32: 	variable_id
	}

	int32		?
	int32		trigger_comment_count
	int32		?
	int32		custom_script_count
	int32		?
	int32		variable_count
	int32		deleted_variables_count

	for each deleted_variable {
		int32		variable_id
	}

	int32		?
	int32		?
	int32		existing_variables_count

	for each existing_variable {
		string		name
		string		type
		int32		?
		int32		is_array
		int32		array_length
		int32		value_set
		string		value
		int32		variable_id
		int32		parent_category_id
	}

	int32		element_count
	int32		?
	int32		?
	string		map_name
	int32		?
	int32		?
	int32		?

	for each category {
		int32		classifier_category
		int32		category_id
		string		category_Name
		int32		is_comment
		int32		?
		int32		parent_category_id

		for each trigger {
			int32		classifier
			string		trigger_name
			string		trigger_comment
			int32		is_comment
			int32		trigger_id
			int32		is_enabled
			int32		is_custom_script
			int32		initially_off
			int32		run_on_map_initialization
			int32		parent_category_id
			int32		subelements_count

			for each event {
				int32		classifier
				string		Event
				int32		enabled
				Parameters	
				int32		?
			}

			for each condition {
				int32		classifier
				string		condition
				int32		enabled
				Parameters
				int32		?
			}
			for each action: {
				int32		classifier
				string		Action
				int32		enabled
				Parameters 
				int32		?
			}

		for each trigger comment {
			int32		classifier
			string		comment_name
			string		comment
			int32		is_comment
			int32		trigger_id
			int32		is_enabled
			int32		is_custom_script
			int32		initially_off
			int32		run_on_map_initialization
			int32		parent_category_id
			int32		subelements_count
		}

		for each custom script {
			int32		classifier
			string		script_name
			string		script_comment
			int32		is_comment
			int32		script_id
			int32		is_enabled
			int32		is_custom_script
			int32		initially_off
			int32		run_on_map_initialization
			int32		parent_category_id
			int32		subelements_count
		}
		
		for each variable {
			int32		classifier
			int32		variable_id
			string		name
			int32		parent_category_id
		}
	}