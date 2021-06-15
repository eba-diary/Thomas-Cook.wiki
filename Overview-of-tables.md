The two main tables are `ships` and `issues`. If you need to add more information for Thomas-Cook passenger lists, you only need to know about the `ships` table, the issues table will be taken care of by reporting mistakes on the Web App.

**Important: You will never need to manually assign the `id` column of anything in these tables. They are automatically assigned.**

# Ships
Each row in the `ships` table represents a specific ship on a given date, there could be multiple ships on the same date and one name of ship could appear on multiple dates.
* `id` - (Integer) An auto-assigned, unique ID number
* `name` - (String) The name of a ship
* `date` - (Date) A human-readable string representing dates that the ships traveled. Example format: `1892-02-06`.
* `lists` - (String) The passenger list for the ship traveled on a given date with commas separating each name. Example format: `Mr. Holman Hunt, Mrs. Holman Hunt, ...`

# Issues
**Note: You do not need to edit this table for adding information in most cases.**

Each row in the `issues` table represents a mistake reported by the users through the report button on the Web App.
* `id` - (Integer) An auto-assigned, unique ID number
* `content` - (String) The content of the report.
* `email` - (String) The email address of the reporter for receiving feedbacks.
* `ship` - (Integer) The id of the ship reported according to the ship table.