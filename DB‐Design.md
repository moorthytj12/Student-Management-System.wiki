# 🧠 Database Design

The application uses **SQLite3** as a lightweight database to store student data locally.

## 📦 Table: `students`

| Field Name     | Type     | Description               |
|----------------|----------|---------------------------|
| `id`           | INTEGER  | Primary Key (Auto Increment) |
| `name`         | TEXT     | Full name of the student  |
| `roll_no`      | TEXT     | Roll number / ID          |
| `email`        | TEXT     | Contact email             |
| `gender`       | TEXT     | Male / Female / Other     |
| `dob`          | TEXT     | Date of birth (YYYY-MM-DD)|
| `course`       | TEXT     | Course enrolled           |
| `contact`      | TEXT     | Phone number              |
| `address`      | TEXT     | Full address              |

## 🔗 Notes

- All operations (insert/update/delete) are performed using parameterized queries.
- Data is validated before insertion to avoid corrupt entries.
