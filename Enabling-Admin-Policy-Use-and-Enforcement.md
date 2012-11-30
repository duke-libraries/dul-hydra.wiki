* Hydra Project documentation on access controls can be found at [https://github.com/projecthydra/hydra-head/wiki/Access-Controls](https://github.com/projecthydra/hydra-head/wiki/Access-Controls).
* Objects that want to make use of an admin policy object must include an "isGovernedBy" relationhip to the admin policy object.  In our setup, this is accomplished by including the [Governable](https://github.com/duke-libraries/dul-hydra/blob/master/lib/dul_hydra/models/governable.rb) model.  By default, all our objects include the Governable model.  The admin policy relationship can be added to an object by calling `object.admin_policy=` .
* Admin policy objects can be loaded into Fedora using `rake repo:load foxml=<path to foxml file>/<filename>.xml`.
* The Hydra config initializer (config/initializers/hydra_config.rb) was edited to include the following within the main Hydra.configure do block:
```ruby
     config[:permissions][:inheritable] = {
      :catchall => "inheritable_access_t",
      :discover => {:group =>"inheritable_discover_access_group_t", :individual=>"inheritable_discover_access_person_t"},
      :read => {:group =>"inheritable_read_access_group_t", :individual=>"inheritable_read_access_person_t"},
      :edit => {:group =>"inheritable_edit_access_group_t", :individual=>"inheritable_edit_access_person_t"},
      :owner => "inheritable_depositor_t",
      :embargo_release_date => "inheritable_embargo_release_date_dt"
    }
```
* The solrconfig.xml file in the conf folder of both the development-core and the test-core of the Hydra Jetty Solr was edited to add the following fields to the "permissions" request handler [Note: This step has to be done individually by each developer since the Hydra Jetty instance used by our project is not maintained in git]:

        inheritable_discover_access_group_t, inheritable_discover_access_person_t,
        inheritable_read_access_group_t, inheritable_read_access_person_t,
        inheritable_edit_access_group_t, inheritable_edit_access_person_t,
        inheritable_depositor_t,
        inheritable_embargo_release_date_dt

## General Information about Enabling Access Control
* By default, Hydra access controls rely on the presence of a role_map_&lt;environment&gt;.yml file in the application config directory to map users to roles.  Cf. role_map_&lt;environment&gt;.yml.sample for an example.
* I think the following point applies to any use of rightsMetadata.  When constructing a rightsMetadata element outside of Hydra/ActiveFedora (e.g., by hand), be sure to use the correct XML format.  To determine the correct XML format, see the xml_template function in the RightsMetadata datastream class (cf. [https://github.com/projecthydra/hydra-head/blob/master/hydra-access-controls/lib/hydra/datastream/rights_metadata.rb](https://github.com/projecthydra/hydra-head/blob/master/hydra-access-controls/lib/hydra/datastream/rights_metadata.rb).  As of this writing, I believe [https://github.com/duke-libraries/dul-hydra/wiki/Default-Rights-Metadata-Datastream](https://github.com/duke-libraries/dul-hydra/wiki/Default-Rights-Metadata-Datastream) provides an example of the correct format.
