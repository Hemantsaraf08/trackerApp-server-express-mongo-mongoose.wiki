### Connecting to MongoDB
1. Get mongoUri string from MongoDB
2. Use mongoose.connect command to connect to DB
3. Verify connection by 
`mongoose.connection.on('connected',()=>{
    console.log('connected to mongo cluster');
})
mongoose.connection.on('error',(e)=>{
    console.error('error is ',e);
})`

### Mongoose Schema
Refer quick start of mongoose docs
MongoDB models are created from these Schema by calling `mongoose.model('modelName', schemaName)` <br/>
to use a model we call `mongoose.model('ModelName')` (only 1 arg) <br/>

We can assign additional properties to Mongoose Schema paths. Ex.<br/>
<pre>
<code>
const blogSchema = new Schema({
    title:  String, //Note: String is shorthand for {type: String}
    author: String,
    body:   String,
    comments: [{ body: String, date: Date }],
    date: { type: Date, default: Date.now },
    hidden: Boolean,
   id:{
      unique: true, 
      required: true,
      type: mongoose.Schema.Types.ObjectId,
      ref: 'Name of other model' //this is the model from which the id is coming
      }
  });
</code>
</pre>
The schema of mongoose can be thought of like an object literal that defines what a class/MongoDB Model must look like and then we create objects from that 