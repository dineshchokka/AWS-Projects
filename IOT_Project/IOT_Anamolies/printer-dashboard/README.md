# Printer Dashboard

## Project Overview

The **Printer Dashboard Visualizer** is a web application that displays data from Printer IoT devices, including event counts, thresholds, and other metrics. The application uses a React front-end and visualizes the data using charts powered by Chart.js. The Printer data is fetched from an AWS backend, with the ability to monitor device-specific events and metrics.

### Features:
- Lists Printer with their event counts and thresholds.
- Visualizes Printer metrics using charts.
- Fetches real-time Printer data and events from an AWS backend.

## Technologies Used

- **React.js**: Front-end library for building the user interface.
- **TypeScript**: For type safety and better development experience.
- **Chart.js (react-chartjs-2)**: Library for rendering device metric charts.
- **AWS Lambda**: Backend functions for fetching device data and events.
- **AWS API Gateway**: To expose the Lambda functions as API endpoints.
- **AWS DynamoDB**: To store device data, events, and thresholds.
- **AWS S3**: For hosting the React application as a static website.

---

## Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-repo/device-event-visualizer.git
   cd printer-dashboard
   ```

2. **Install dependencies**:
   Run the following command to install the required npm packages:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm start
   ```
   The application will be available at `http://localhost:3000`.

4. **Build the production version**:
   To create a production build, use:
   ```bash
   npm run build
   ```
   This will generate the optimized static files in the `build` directory.

---

## Deployment to AWS S3

### Step 1: Build the Application
- Run the following command to build your React app for production:
  ```bash
  npm run build
  ```
  This generates a `build` folder with the production-ready files.

### Step 2: Create an S3 Bucket
1. Go to the **AWS Management Console** and open **S3**.
2. Click on **Create Bucket**.
   - Provide a unique bucket name (e.g., `printer-dashboard-visualizer`).
   - Choose the appropriate region.
3. Enable **Static Website Hosting** under the **Properties** tab:
   - Set **Index document** to `index.html`.
   - Set **Error document** to `index.html`.

### Step 3: Set Permissions
1. Go to the **Permissions** tab of the bucket.
2. Add the following bucket policy to make the contents publicly accessible:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
   ```
   Replace `your-bucket-name` with the actual name of your bucket.

### Step 4: Upload Files
1. Go to the **Objects** section of your S3 bucket and click **Upload**.
2. Upload all the files from the `build` folder.
3. After uploading, you can access your website using the S3 website URL:
   ```
   http://your-bucket-name.s3-website-region.amazonaws.com
   ```

---

## API Architecture Overview

- **AWS Lambda Functions**: These functions fetch the device data and events from DynamoDB. The data is processed and returned to the React app via API Gateway.
  
- **AWS API Gateway**: Exposes the Lambda functions as API endpoints:
  - `/printers`: Fetches the list of devices.
  - `/printers/{PrinterId}/events`: Fetches events for a specific device.

- **AWS DynamoDB**: The data store for printer profiles, event counts, and threshold values.

---

## Additional Features

### Device Data Structure (DynamoDB):
- **PrinterId**: Partition key (string).
- **EventCount**: Number of events triggered by the device (number).
- **OutOfBoundsCount**: Count of how many times the device exceeded thresholds (number).
- **Thresholds**: An object containing upper and lower thresholds for the device.
- **TimeWindow**: Time window for anomaly detection (number).

---

## Conclusion

This project demonstrates a complete serverless architecture using AWS services like Lambda, API Gateway, DynamoDB, and S3. The front-end application uses React and Chart.js to visualize device metrics. The deployment process is straightforward, using AWS S3 to host the static assets and AWS services for the backend API.
























Project Objective
The goal of this assignment is to develop an interactive Printer Dashboard Visualizer, a web application that provides real-time insights into the performance of IoT-enabled printers at EpicReads. The dashboard will leverage AWS backend services and visualize critical metrics such as event counts, threshold breaches, and performance trends.

Project Scope
Real-Time Monitoring: Display key printer metrics, including event frequency, anomaly detection, and operational status.

Interactive Visualizations: Use Chart.js to present data trends.

Scalable Architecture: Utilize AWS services like Lambda, API Gateway, and DynamoDB for backend support.

Secure Access: Ensure data is securely retrieved from AWS services.





Instructions
Task 1: Set Up the React Application
Step 1: Initialize the Project
Install Node.js (if not already installed).

Initialize a new React project with TypeScript:

npx create-react-app epicreads-printer-dashboard --template typescript
cd epicreads-printer-dashboard
Install required dependencies:

npm install chart.js react-chartjs-2 axios
Step 2: Project Structure
Organize your project as follows:

epicreads-printer-dashboard/
│-- src/
│   ├── components/
│   │   ├── PrinterList.tsx
│   ├── interfaces/
│   │   ├── printers.ts
│   ├── App.tsx
│   ├── index.tsx
│-- package.json
│-- tsconfig.json
│-- README.md
Step 3: Create API Service
Inside the App.tsx file, add the following code to fetch printer data from AWS API Gateway:

import axios from 'axios';
 
const API_BASE_URL = 'https://<your-api-gateway-endpoint>/v1';
 
export const fetchPrinterData = async () => {
  try {
    const response = await axios.get(`${API_BASE_URL}/printers`);
    return response.data;
  } catch (error) {
    console.error("Error fetching printer data", error);
    throw error;
  }
};
Task 2: Develop the Dashboard Components
Step 1: Create Printer List Component
Inside components/PrinterList.tsx, add the following code:

import React, { useEffect, useState } from 'react';
import { fetchPrinterData } from '../services/apiService';
 
interface Printer {
  PrinterId: string;
  EventCount: number;
  Thresholds: { Lower: number; Upper: number };
}
 
const PrinterList: React.FC = () => {
  const [printers, setPrinters] = useState<Printer[]>([]);
 
  useEffect(() => {
    fetchPrinterData().then(setPrinters).catch(console.error);
  }, []);
 
  return (
    <div>
      <h2>Printer List</h2>
      <ul>
        {printers.map((printer) => (
          <li key={printer.PrinterId}>
            {printer.PrinterId} - Events: {printer.EventCount} (Thresholds: {printer.Thresholds.Lower} - {printer.Thresholds.Upper})
          </li>
        ))}
      </ul>
    </div>
  );
};
 
export default PrinterList;
Step 2: Printer Interfaces
Inside interfaces/Printer.ts, add the following:

export interface Thresholds {
  Upper: number;
  Lower: number;
}
 
export interface Printer {
  PrinterId: string;  // This is the primary key in DynamoDB, not 'id'
  EventCount: number;  // This exists in your DynamoDB schema
  OutOfBoundsCount?: number;  // Optional field based on DynamoDB item
  Thresholds: Thresholds;  // Nested object for thresholds
  TimeWindow?: number;  // Optional field based on DynamoDB item
}
Task 3: Set Up the AWS Backend
Step 1: Create API Gateway Endpoint
Navigate to the AWS Management Console > API Gateway.

Create a new HTTP API.

Set up a GET method with the endpoint /printers that triggers an AWS Lambda function.

Step 2: Create Lambda Function
Deploy a Lambda function to fetch data from DynamoDB:

import boto3
import json
 
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('PrinterProfiles')
 
def lambda_handler(event, context):
    response = table.scan()
    return {
        'statusCode': 200,
        'body': json.dumps(response['Items'])
    }
Deploy using AWS CLI:

zip function.zip lambda_function.py
aws lambda create-function --function-name GetPrinters \
  --runtime python3.9 --role arn:aws:iam::<account-id>:role/iot_lambda_role \
  --handler lambda_function.lambda_handler --zip-file fileb://function.zip
Step 3: Connect API Gateway to Lambda
In API Gateway, integrate the GET request to trigger your Lambda function.

Deploy the API and note the generated endpoint URL.

Task 4: Testing the Dashboard
Start the React development server:

npm start
Open the app in your browser and verify:

The printer list loads correctly.

The chart displays accurate event counts.

Console logs show no errors.

Task 5: Deployment (Optional)
Deploy the React app using AWS Amplify:

Commit your project to GitHub.

Create S3 Bucket and Enable static hosting

Build application

Deploy using Github action

Deliverables
Source code for the dashboard (React front-end and AWS Lambda back-end).

Screenshots showing:

Dashboard with printer event visualizations.

API Gateway setup.

Lambda execution and DynamoDB data.

A brief report summarizing:

Architecture choices.

Key functionalities.

Observations from the visualized data.

Expected Outcome
By completing this assignment, you will:

Gain hands-on experience with front-end and back-end integration using AWS.

Develop skills in working with React, AWS Lambda, and DynamoDB.

Improve visibility into IoT printer operations through interactive data visualization.

Notes: This project further enhances EpicReads' operational efficiency by providing real-time insights into printer performance. Following the completion of this assignment, future enhancements could include authentication, advanced filtering, and predictive analytics.

Questions for this assignment
Deliverables

Source code for the dashboard backend.


Screenshots showing:

- API Gateway setup.

- Lambda execution and DynamoDB data.


A brief report summarizing:

- Architecture choices.

- Key functionalities.

Deliverables

Source code for the dashboard front end.


Screenshots showing:

- Code, Dashboard


A brief report summarizing:

- Observations from the visualized data.