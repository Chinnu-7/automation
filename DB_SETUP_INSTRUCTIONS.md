# Database Setup Instructions

To connect your dashboard to MySQL, follow these steps:

## 1. Install Dependencies
Open your terminal in this folder (`viswam`) and run:
```bash
npm install
```

## 2. Setup MySQL Database
Log in to your MySQL database and run the following SQL commands to create the database and table:

```sql
CREATE DATABASE IF NOT EXISTS viswam_db;
USE viswam_db;

CREATE TABLE IF NOT EXISTS schools (
    school_id VARCHAR(50) PRIMARY KEY,
    school_name VARCHAR(255) NOT NULL,
    principal_email VARCHAR(255) NOT NULL,
    mobile_number VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Optional: Insert sample data
INSERT INTO schools (school_id, school_name, principal_email) VALUES
('SAC-001', 'Sri Adichunchanagiri Central School, Kuvempunagar', 'principal.kuvempunagar@adichunchanagiri.org'),
('SAC-002', 'BGS International Public School', 'principal@bgsips.edu.in'),
('SAC-003', 'SJBGS', 'contact@sjbgs.org')
ON DUPLICATE KEY UPDATE school_name=school_name;
```

## 3. Configure Credentials
Open `server.js` and update the `dbConfig` object with your actual MySQL credentials:
```javascript
const dbConfig = {
    host: 'localhost',
    user: 'YOUR_USERNAME',
    password: 'YOUR_PASSWORD',
    database: 'viswam_db'
};
```

## 4. Run the Server
Start the backend server:
```bash
node server.js
```
You should see: `✅ Connected to MySQL Database`

## 5. View Dashboard
Open `main page.html` in your browser. It will now try to fetch schools from your database!
