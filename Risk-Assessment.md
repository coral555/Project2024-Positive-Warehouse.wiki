<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <table class="risk-table">
        <thead>
            <tr>
                <th>Risk ID</th>
                <th>Risk</th>
                <th>Impact</th>
                <th>Likelihood</th>
                <th>Mitigation Strategy</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>R1</td>
                <td>Working with an unfamiliar environment can cause development delays and reduce the product's quality</td>
                <td>Low</td>
                <td>High</td>
                <td>We will spend a lot of time learning the tools needed and pick up the phase in order to deliver a good product on time</td>
            </tr>
            <tr>
                <td>R2</td>
                <td>Delay in schedule</td>
                <td>High</td>
                <td>High</td>
                <td>We schedule meetings twice a week, so progress can be measured</td>
            </tr>
            <tr>
                <td>R3</td>
                <td>The customer will be unhappy with the end product</td>
                <td>High</td>
                <td>Low</td>
                <td>Keep in touch with the customer and get frequent feedback</td>
            </tr>
            <tr>
                <td>R4</td>
                <td>Poor user experience</td>
                <td>Medium</td>
                <td>High</td>
                <td>Conduct user testing, collect feedback, and iterate on design</td>
            </tr>
            <tr>
                <td>R5</td>
                <td>Cross-browser compatibility issues</td>
                <td>Medium</td>
                <td>Medium</td>
                <td>Test the website across different browsers, apply fixes as needed</td>
            </tr>
            <tr>
                <td>R6</td>
                <td>Unauthorized access to sensitive data</td>
                <td>High</td>
                <td>Low</td>
                <td>Implement strong authentication mechanisms, emphasize authentication tests</td>
            </tr>
        </tbody>
    </table>
</body>
</html>


body {
    font-family: Arial, sans-serif;
    margin: 20px;
}

.risk-table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
}

.risk-table th, .risk-table td {
    border: 1px solid #ddd;
    padding: 8px;
}

.risk-table th {
    background-color: #f2f2f2;
    text-align: left;
}

.risk-table tr:nth-child(even) {
    background-color: #f9f9f9;
}

.risk-table tr:hover {
    background-color: #ddd;
}

.risk-table th, .risk-table td {
    padding-top: 12px;
    padding-bottom: 12px;
    text-align: left;
}
