# Day 27: Lambda Service
**Roll Number:** STU-00061

---

### **1. Core Concepts & Theory — Simple Definitions & Analogies**

#### What is Serverless Computing?
Traditionally, if you wanted to run a Python script or a web API on AWS, you had to launch an **EC2 virtual server**, pick an OS (Ubuntu), install Python/dependencies, manage security patches, keep it running 24/7, and pay for it even when nobody was using it.

With **Serverless Computing**, you simply **upload your code**—and AWS handles all the servers, scaling, patching, and uptime behind the scenes. You only pay for the exact **milliseconds** your code runs.

- **Real-World Analogy:**
  - **EC2 (Traditional Server):** Buying a car. You pay for insurance, parking, and maintenance even when the car sits parked in your garage all week.
  - **AWS Lambda (Serverless):** Taking a taxi/Uber. You only pay when you ride, and the moment the trip ends, you stop paying.

#### What is AWS Lambda?
**AWS Lambda** is Amazon's serverless, **event-driven compute service** that runs your code in response to events (such as an HTTP request, a file upload to S3, a database change, or a scheduled timer) without provisioning or managing servers.

#### Key Building Blocks of a Lambda Function
| Concept | Simple Meaning |
| :--- | :--- |
| **Handler (`lambda_handler`)** | The starting function inside your code that AWS Lambda calls when the function runs. |
| **`event`** | A JSON dictionary containing the **input data** passed into your function (e.g., `n1`, `n2`, `operation`). |
| **`context`** | Metadata about the current execution (request ID, remaining time, memory limit, etc.). |
| **Runtime** | The programming language environment managed by AWS (here, **Python 3.14**). |
| **Execution Role (IAM)** | Permissions telling Lambda what other AWS services it can access (by default, uploading logs to **Amazon CloudWatch Logs**). |
| **Function URL** | A built-in, dedicated **HTTPS endpoint** that lets anyone trigger your Lambda function directly from a browser or API client. |
| **CloudWatch Logs** | Automatic log storage capturing `print()` statements, `START`, `END`, `REPORT` metrics, duration, and errors. |

#### Synchronous vs. Asynchronous Invocation
- **Synchronous:** The caller triggers Lambda and **waits** until the function finishes and returns the response immediately (used for APIs, Function URLs, and console tests).
- **Asynchronous:** The caller sends the event to a queue and receives an immediate acknowledgement with a request ID while Lambda processes the job independently in the background.

#### Understanding Cold Start vs. Warm Start (Metrics from Our Logs)
When you run a Lambda test, look at the **Summary** section:
- **`Init duration` (~103–113 ms):** Appears on a **cold start** when AWS spins up a fresh container environment and loads your Python runtime for the first time.
- **`Duration` (~2–29 ms):** The actual time your Python function took to execute.
- **`Billed duration`:** The time AWS bills you for (rounded up to the nearest millisecond).
- **`Max memory used` (34 MB out of 128 MB configured):** Shows how lightweight our serverless Python functions are.

#### EC2 vs. AWS Lambda — Quick Comparison
| Feature | Amazon EC2 | AWS Lambda |
| :--- | :--- | :--- |
| **Server Management** | You manage OS, patches, scaling | Fully managed by AWS |
| **Pricing Model** | Pay for uptime (even when idle) | Pay only per request & execution time (ms) |
| **Scaling** | Manual or Auto Scaling Groups | Automatic and instant |
| **Best For** | Long-running apps, databases, Jenkins | APIs, webhooks, automation, microservices |

---

### **2. Step-by-Step Guide**

#### 1. Create a New Lambda Event Function (`demo-lamda`)
In the AWS Console, I navigated to **Lambda → Event Functions → Create function**, chose **Author from scratch**, entered **`demo-lamda`** as the **Function name**, kept **AWS-managed runtimes**, and selected **`Python 3.14`** as the **Runtime**.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Create AWS Lambda Function demo-lamda" width="700">
</a>

---

#### 2. Confirm Function Created Successfully
AWS displayed the green banner confirming **`demo-lamda`** was successfully created and opened the built-in browser code editor showing `lambda_function.py`.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - Confirm demo-lamda Created Successfully" width="700">
</a>

---

#### 3. Write & Deploy Python Code in `lambda_function.py`
I updated `lambda_function.py` to print a log message to CloudWatch and return a JSON HTTP `200` response, then clicked **Deploy (`Ctrl+Shift+U`)**:

```python
import json

def lambda_handler(event, context):
    print("Hello Devsecops Students")
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }
```

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Write and Deploy lambda_function.py" width="700">
</a>

---

#### 4. Create & Save a Test Event (`demo-test`)
Under the **Test** tab, I kept **Invocation type** set to **Synchronous**, named the test event **`demo-test`**, and saved it with an empty JSON payload (`{}`).

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - Create and Save demo-test Event" width="700">
</a>

---

#### 5. Run `demo-test` & Inspect Execution Logs
Clicking **Test** returned **`statusCode: 200`** with **`"Hello from Lambda!"`**. The **Summary** and **Log output** confirmed:
- **Duration:** `2.19 ms` | **Init duration:** `113.71 ms` | **Billed duration:** `116 ms`
- **Memory:** `34 MB` used out of `128 MB` configured
- **CloudWatch Log:** `Hello Devsecops Students`

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Run demo-test and View CloudWatch Logs" width="700">
</a>

---

#### 6. Open Function URL Configuration
To expose the Lambda function over HTTPS without setting up API Gateway, I went to **Configuration → Function URL** and clicked **Edit**.

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - Open Function URL Settings" width="700">
</a>

---

#### 7. Configure Public Access (`Auth type: NONE`)
I selected **`NONE`** under **Auth type** (which automatically attaches a public resource-based policy allowing `lambda:InvokeFunctionUrl`) and clicked **Save**.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Configure Function URL Auth Type NONE" width="700">
</a>

---

#### 8. Verify Generated Function URL
AWS confirmed the changes were saved and generated a public HTTPS **Function URL** (`https://5xkheo72a5m6idenprghlbgpli0fzzmf.lambda-url.us-east-1.on.aws/`) with **Invoke mode: `BUFFERED`**.

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Verify Saved Function URL" width="700">
</a>

---

#### 9. Test the Function URL in the Browser
Opening the **Function URL** directly in Chrome invoked **`demo-lamda`** live over HTTPS and returned **`"Hello from Lambda!"`**.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Open Function URL in Browser" width="700">
</a>

---

#### 10. Create Event-Driven Calculator (`calculation-function`)
I created a second Lambda function named **`calculation-function`** that reads `n1`, `n2`, and `operation` from the input `event` JSON, performs `add`, `subtract`, `multiply`, or `divide`, and returns proper HTTP **`400`** errors for divide-by-zero or invalid operations:

```python
import json

def lambda_handler(event, context):
    n1 = float(event['n1'])
    n2 = float(event['n2'])
    operation = event['operation'].lower()

    if operation == "add":
        result = n1 + n2
    elif operation == "subtract":
        result = n1 - n2
    elif operation == "multiply":
        result = n1 * n2
    elif operation == "divide":
        if n2 == 0:
            return {
                'statusCode': 400,
                'body': json.dumps({'error': 'Cannot divide by zero'})
            }
        result = n1 / n2
    else:
        return {
            'statusCode': 400,
            'body': json.dumps({'error': 'Invalid operation'})
        }

    return {
        'statusCode': 200,
        'body': json.dumps({'result': result})
    }
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Write calculation-function Python Code" width="700">
</a>

---

#### 11. Configure Multiplication Test Event (`new`)
Under the **Test** tab of **`calculation-function`**, I created a synchronous test event named **`new`** with the following JSON payload:

```json
{
  "n1": 20,
  "n2": 5,
  "operation": "multiply"
}
```

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Configure Multiply Test Event JSON" width="700">
</a>

---

#### 12. Verify Successful Multiplication Response (`100.0`)
Running the test returned **`statusCode: 200`** with **`{"result": 100.0}`** (`Duration: 2.06 ms`, `Init duration: 103.96 ms`, `Billed duration: 107 ms`, `Max memory used: 34 MB`).

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Multiplication Test Result 100.0" width="700">
</a>

---

#### 13. Configure Divide-by-Zero Error Test Event
To verify our error handling, I updated the **`new`** test event JSON to divide `20` by `0`:

```json
{
  "n1": 20,
  "n2": 0,
  "operation": "divide"
}
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="13 - Configure Divide by Zero Test Event" width="700">
</a>

---

#### 14. Verify Graceful Error Handling (`statusCode: 400`)
Running the divide-by-zero test caught the invalid input cleanly and returned **`statusCode: 400`** with **`{"error": "Cannot divide by zero"}`** (`Duration: 28.99 ms`, `Billed duration: 29 ms`, `Max memory used: 34 MB`).

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="14 - Divide by Zero Error Response 400" width="700">
</a>

---

### **3. Learning Outcomes**
- Understood **serverless computing** and **AWS Lambda** fundamentals (`event`, `context`, handlers, runtimes, IAM execution roles, cold vs. warm starts, and synchronous vs. asynchronous invocation).
- Created, deployed, and tested **`demo-lamda`** using **Python 3.14**, inspected **CloudWatch execution metrics**, and exposed it publicly via a **Lambda Function URL** (`Auth type: NONE`).
- Built an event-driven **`calculation-function`** that processes dynamic JSON inputs and handles edge cases gracefully (`statusCode: 400` for divide-by-zero).