### Current Schemas

```ruby
  create_table "event_logs", force: true do |t|
    t.datetime "event_date_time"
    t.string   "agent_type"
    t.integer  "user_id"
    t.string   "software_agent_value"
    t.string   "action"
    t.string   "model"
    t.string   "object_identifier"
    t.string   "application_version"
    t.text     "comment"
    t.datetime "created_at"
    t.datetime "updated_at"
  end

  create_table "preservation_events", force: true do |t|
    t.datetime "event_date_time"
    t.text     "event_detail"
    t.string   "event_type"
    t.string   "event_id_type"
    t.string   "event_id_value"
    t.string   "event_outcome"
    t.text     "event_outcome_detail_note"
    t.string   "linking_object_id_type"
    t.string   "linking_object_id_value"
    t.datetime "created_at",                null: false
    t.datetime "updated_at",                null: false
  end
```

### Schema migration - EventLog

```
# Clarifies that it is not related to an "identifier" metadata value
rename "object_identifier" -> "pid"  

# For PE event_detail
string "detail"

# For PE event_outcome
string "outcome"

# For PE event_outcome_detail_note
text "outcome_detail"

# Redundant -- only possibly needs to be recorded on a purge, if ever
drop "model"                         

# Implicit: "person" if user_id present, otherwise "software"
drop "agent_type"                    

# Not used, probably covered by "application_version"
drop "software_agent_value"          
```

Post-migration: Update null "outcome" values to "success".

### Data Migration - PreservationEvent to EventLog

Migrate from/to columns:
```
PreservationEvent         -> EventLog
-------------------------------------------
event_date_time           -> event_date_time
event_id_type             -> (DROPPED, use "Duke Digital Repository Event ID" on export)
event_id_value            -> (DROPPED, use EventLog id on export)
event_detail              -> detail         
event_type                -> action
event_outcome             -> outcome        
event_outcome_detail_note -> outcome_detail 
linking_object_id_type    -> (DROPPED -- always "object")
linking_object_id_value   -> pid            
created_at                -> created_at
updated_at                -> updated_at
```
