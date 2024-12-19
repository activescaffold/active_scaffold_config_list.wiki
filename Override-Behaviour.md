# Changing the form

To change what is available in the config list form, there are few helpers which can be defined:

## config_list_columns?

To control if columns can be changed, defaults to return true

## config_list_sorting?

To control if sorting can be changed, defaults to return true

## config_list_columns

Returning the available columns to select which ones are used in the list. It must return the columns in the same order as they are in `config_list_params`, to respect the order established by the user. Each item in the array must be an array of 2 items, label and column name (as symbol).

# Changing how data is stored

In the controller, there are few methods which can be overrided to change how the data is stored, in the DB or the session, which is controlled by the setting `config_list.save_to_user`.

## config_list_session_storage_key

It's the value for `controller_id` argument (the first argument) passed to the method defined in `config_list.save_to_user`, when data is saved to DB. It defaults to active_scaffold_session_storage_key, but can be changed to use a different key value.

## config_list_controller_name

It's the value for `controller_name` argument (the second argument) passed to the method defined in `config_list.save_to_user`, when data is saved to DB. It defaults to controller_name, but can be changed to use a different key value.

## custom_config_list_session_storage

Define it to return a hash to save the config list when data is not saved to the DB, when `config_list.save_to_user` is not set. It may be a hash from the session, or whatever other method. It defaults to save in the session, using `active_scaffold_session_storage`.

It could be used to get data from DB, for example to have a common config, instead of per user, getting the value from the DB. To persist the changes in the DB, `delete_config_list_params` and `save_config_list_params` should be changed too.