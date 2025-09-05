## Node Js
- Node Js is non-blocking
- Node Js runs on Single Threaded Loop
- Off loads heavy work (file system, database etc) to background thread
- Always use asynchronous (Promise and async-await) to maximize performance
### Performance
- Blocking codes halt the loop -> affect performance

Always use asynchronous API and use Promise or async/await to avoid callback hell
```javascript
// Blocking
const data = fs.readFileSync('file.txt');
console.log(data);
// Non-blocking
const fs = require('fs/promises');
async function readFile() {
  const data = await fs.readFile('file.txt', 'utf8');
  console.log(data);
}
```
Dont block event loop
```javascript
// Blocks event loop for 5 seconds!
function blockCPU() {
  const start = Date.now();
  while (Date.now() - start < 5000) {}
}
//Good (Offload to Worker Thread)
const { Worker } = require('worker_threads');

function runHeavyTask() {
  return new Promise((resolve, reject) => {
    const worker = new Worker('./heavyTask.js'); //CPU Intensive task should be in the worker
    worker.on('message', resolve);
    worker.on('error', reject);
  });
}
```
### Security
sql 
- use parameter in sql to prevent sql injection
```javascript
const query = 'SELECT * FROM users WHERE email = ?';
connection.query(query, [req.body.email]);
```
jwt
```javascript
const jwt = require('jsonwebtoken');

const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET, {
  expiresIn: '1h'
});
```
```javascript
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```
helmet
- protect from xss, clickjacking and other header settings.
```javascript
const helmet = require('helmet');
app.use(helmet());
```
.env
```javascript
require('dotenv').config();
const dbPassword = process.env.DB_PASSWORD;
```
valdate input
```javascript
const Joi = require('joi');

const schema = Joi.object({
  username: Joi.string().alphanum().min(3).max(30).required(),
  password: Joi.string().pattern(new RegExp('^[a-zA-Z0-9]{6,30}$')).required()
});
const { error } = schema.validate(req.body);
if (error) {
  return res.status(400).send(error.details[0].message);
}
```
rate limiter
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
app.use('/api/', limiter);
```
use https
```javascript
app.use((req, res, next) => {
  if (req.headers['x-forwarded-proto'] !== 'https') {
    return res.redirect('https://' + req.headers.host + req.url);
  }
  next();
});
```
sanitize data before input or clean xss
```javascript
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');

app.use(mongoSanitize());
app.use(xss());
```