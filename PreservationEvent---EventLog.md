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

## Schema migration - EventLog

- rename "object_identifier" -> "pid"
- string "detail"
- string "outcome"
- text "outcome_detail"
- drop "model"

## Data Migration - PreservationEvent to EventLog

Copy values from/to columns having same names:
- event_date_time
- created_at
- updated_at

Migrate from/to columns:
```
PreservationEvent         -> EventLog
---------------------------------------------------------------------------------
event_detail              -> detail            (new)
event_type                -> action
event_outcome             -> outcome           (new - default: "success")
event_outcome_detail_note -> outcome_detail    (new)
linking_object_id_value   -> pid               
```

Columns not migrated from PreservationEvent:
- linking_object_id_type
- event_id_type
- event_id_value
