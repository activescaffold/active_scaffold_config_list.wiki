## custom_config_list_session_storage <small>controller method</small>

If this method is defined, it must return a hash, and it will be used to save the list configuration for the controller when saving into the session (default).

## default_columns

If you do not want to show all columns as a default you may define some.

```rb
conf.config_list.default_columns = [:name, founded_on]
```

Otherwise, it will default to show all columns in `list.columns`, which are all available columns to choose from in the configure action. So when `default_columns` is not set, it defaults to show all available columns, and user only can remove some columns to configure the view.

Defining `default_columns` allows to show a few columns only by default, and user may add more columns from the available columns in `list.columns`.

## draggable <small><em>global local</em></small>

Enable draggable lists to select displayed columns, showing 2 lists to drag from available to selected. Columns can be sorted in the selected list. This setting is enabled by default.

![image](https://github.com/user-attachments/assets/eae8d8bf-b32f-4e76-b288-8c6f940b9678)

When it's disabled a list of available columns is displayed, with a checkbox to select the displayed columns, and can be sorted with drag and drop:

![image](https://github.com/user-attachments/assets/79147c8a-5fc5-48c8-b2d8-1401fe19ad73)

## label <small><em>local</em></small>

The heading used for the Config List form. The default value uses `:config_list_model` translation, which defaults to 'Configure Columns for Model', using the core's label for the model name.

## link <small><em>global local</em></small>

The action link used to tie the `show_config_list` action to the List table, with 'Configure' label.  Most likely, you'll use this to change the label for your link. The default security method for the action link is `:config_list_authorized?`.

## save_to_user <small><em>global local</em></small>

The configuration data for the controller will be saved on the session. It can be saved on the DB defining a method on the user model (the one returned by current_user method defined in [ActiveScaffold#Security](https://github.com/activescaffold/active_scaffold/wiki/Security), `current_user_method`) to return a record for current controller, or empty record if user has no list configuration, and setting config_list to use that method.

The model storing list configuration must have a config_list text column storing the columns list, and config_list_sort serialized text column, a controller_id string column and user_id to save configuration for each user and controller. For example:

```rb
# == Schema Information
#
# Table name: list_configurations
#
#  id                  :bigint           not null, primary key
#  config_list         :text
#  config_list_sorting :text
#  created_at          :datetime         not null
#  updated_at          :datetime         not null
#  controller_id       :string(255)
#  user_id             :bigint
#
# Indexes
#
#  index_list_configurations_on_user_id  (user_id)
#

class ListConfiguration < ApplicationRecord
  belongs_to :user
  serialize :config_list_sorting, JSON
end
```

The method defined in `save_to_user` will receive 2 arguments, `controller_id` and `controller_name`, but only need to save one of them, depending if user configuration must be shared or not. The `controller_id` argument will be different in embedded controllers with different conditions, nested controllers with different parent id and regular controllers, as it will use `active_scaffold_session_storage_key`, so use it to save and load saved list configuration if you don't want to share list configuration between different embedded scaffolds or nested list. Otherwise, save `controller_name` so the same list configuration will be used by any instance of the same controller, either embedded or nested or regular.

```rb
class User < ActiveRecord::Base
  has_many :list_configurations
  def config_list_for(controller_id, controller_name)
    # Use controller_id to allow having different columns on different nested or embedded conditions
    list_configurations.where(controller_id: controller_id).first_or_initialize
    # Or use controller_name for one configuration for the controller, even embedded or nested
    list_configurations.where(controller_id: controller_name).first_or_initialize
  end
end
```



