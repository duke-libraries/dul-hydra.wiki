https://github.com/duke-libraries/dul-hydra/issues/290

### New Form

Select Collection (required - preset if launched from "Add Item" link on collection page)

Select one or more files to upload (required)

Enter descriptive metadata (title required)

SUBMIT

### Controller Action

- Create a new Item
- Set the descriptive metadata
- Add the item to the collection
- Set the item's admin policy to the collection's admin policy, if present
- Copy the permissions on the collection to the item
- Grant the edit permission to the user creating the item
- Create a "creation" PreservationEvent for the item
- For each file:
  - Create a new Component
  - Set the file to the component's content
  - Add the component to the item
  - Generate a thumbnail for the component (if appropriate for the file type)
  - Set the source term (dc:source) to the original file name
  - Set the component's admin policy to the collection's admin policy, if present
  - Copy the permissions on the collection to the component
  - Grant the edit permission to the user creating the component
  - Create an "ingestion" PreservationEvent for the Component
- Copy the thumbnail from the first Component that has one to the Item thumbnail
- Copy the Item thumbnail, if it has one to the Collection, unless it already has one

REDIRECT TO ITEM SHOW PAGE
