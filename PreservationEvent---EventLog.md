## Schemas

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

## Data Migration

```
PreservationEvent         -> EventLog

event_detail              -> detail
event_type                -> action
event_outcome             -> outcome (new - default: "success")
event_outcome_detail_note -> outcome_detail
linking_object_id_value   -> object_identifier
created_at                -> created_at
updated_at                -> updated_at
```

Columns not migrated:

- linking_object_id_type
- event_id_type
- event_id_value
