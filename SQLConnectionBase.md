# class `SQLConnectionBase` extends [ConnectionBase](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase) [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L25)

`SQLConnectionBase` is a support class for all other
 SQL connection drivers built for Mythix ORM. It isn't
 intended to be used on its own, but rather to add SQL
 support to all other Mythix ORM SQL connections.


### **<a name="property-DefaultQueryGenerator"></a>static property `SQLConnectionBase::DefaultQueryGenerator` = `SQLQueryGeneratorBase`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L26)



<br>

### **<a id="method-_escape"></a>method `SQLConnectionBase::_escape`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L54)
The low-level DB interface for escaping a
 value. By default this function uses the
 [sqlstring](https://www.npmjs.com/package/sqlstring)
 module to escape values. However, the `escape`
 method for whatever database the connection is
 using should be used instead of this. This is
 a "default implementation" that is meant as a
 fallback when a connection doesn't provide its
 own, but each connection should provide its own
 when it is able.

 **Notes**:
   * This method escapes "values" that are given in
   the underlying query language of the database.
   To escape identifiers, use the [ConnectionBase._escapeID](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-_escapeID)
   instead.

 **Arguments**:
  * `value`: `any`

       The value to escape. This could be a number, a boolean,
            a string, or anything else that can be provided to your
            specific database.

 **Return value**: `string`

   The value provided, escaped for the specific
   underlying database driver.


<br>

### **<a id="method-_escapeID"></a>method `SQLConnectionBase::_escapeID`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `string`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L80)
Low-level database method for escaping an identifier.
 Each database driver should provide its own version of
 this method. This is the "default" method Mythix ORM
 provides as a "fallback" to database drivers that don't
 supply their own.

 It works by first stripping all quotes (single `'`, double `"`, and backtick `` ` ``)
 from the provided `value`. After this, it will split on the period (dot) character
 `.`, and then will map each resulting part through [sqlstring](https://www.npmjs.com/package/sqlstring)
 `escapeId` method, finally re-joining the parts with a period `.` character.

 The extra processing is to allow for already escaped identifiers to not be double-escaped.

 **Arguments**:
  * `value`: `string`

       The identifier to escape.

 **Return value**: `string`

   The provided identifier, escaped for the underlying database.


<br>

### **<a id="method-buildModelDataMapFromSelectResults"></a>method `SQLConnectionBase::buildModelDataMapFromSelectResults`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`result`: `{ rows: Array<any>; columns: Array<string>; }`,<br>): `{ [key: string]: Array<object> }`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L232)
This method will take a `{ rows: Array<any>; columns: Array<string>; }` result from
 a `SELECT` statement, and build a map of model data and sub-model data
 to be later turned into model instances by [SQLConnectionBase.buildModelsFromModelDataMap](./SQLConnectionBase#user-content-method-buildModelsFromModelDataMap).

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine that was used to generate the `SELECT` statement that returned these results.
  * `result`: `{ rows: Array<any>; columns: Array<string>; }`

       The results as returned by the database, used to build the data map to later construct model instances.

 **Return value**: `{ [key: string]: Array<object> }`

   Return `result` from the database, mapped to the models that were projected. Each key in
   this object will be a model name, and each value an array of model attributes. The model
   attributes in each array of models represents a model instance that will be created later
   using these attributes. There is a special key `Symbol.for('@_mythix/orm-sql-base/SQLConnectionBase/ModelRelations')`
   that can be present on any object of model attributes (a model). This special key--if present--will be
   another mapped object that represents "sub-models" that are "owned" by the model that has this
   special key. This is used when projecting and loading "related models" during a load operation.

 **See also**: [SQLConnectionBase.buildModelsFromModelDataMap](./SQLConnectionBase#user-content-method-buildModelsFromModelDataMap)



<br>

### **<a id="method-buildModelsFromModelDataMap"></a>method `SQLConnectionBase::buildModelsFromModelDataMap`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`modelDataMap`: `{ [key: string]: Array<object> }`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`callback`?: (RootModel: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model), model: [Model](https://github.com/th317erd/mythix-orm/wiki/Model)) => [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>): Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)>** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L437)
Take the result from a [SQLConnectionBase.buildModelDataMapFromSelectResults](./SQLConnectionBase#user-content-method-buildModelDataMapFromSelectResults) call
 and instantiate all models defined by the model attribute map.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine that was used to generate the `SELECT` statement that returned these results.
  * `modelDataMap`: `{ [key: string]: Array<object> }`

       The result from a call to [SQLConnectionBase.buildModelDataMapFromSelectResults](./SQLConnectionBase#user-content-method-buildModelDataMapFromSelectResults).
  * `callback`?: (RootModel: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model), model: [Model](https://github.com/th317erd/mythix-orm/wiki/Model)) => [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       A callback that is called for each *root model* instance created from the provided `modelDataMap`.
            Sub-models, or other models projected for the operation will not be passed through this callback.
            Only instances of the "root model" (or "target model") of the query will be passed through this
            callback. This callback **must** return the original model instance provided to it, or an equivalent
            model instance (possibly the same instance modified by the callback).

 **Return value**: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)>

   An array of all fully-instantiated "root models" returned from the `SELECT` query, including
   any "sub-models" that were loaded along-side them. All models will be marked "clean".

 **See also**: [SQLConnectionBase.buildModelDataMapFromSelectResults](./SQLConnectionBase#user-content-method-buildModelDataMapFromSelectResults)



<br>

### **<a id="method-createTable"></a>method `SQLConnectionBase::createTable`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `undefined`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L617)
Create the table/bucket defined by `Model`.

 **Notes**:
   * Mythix ORM always refers to data-spaces as "tables", even though
   they might actually be "buckets" for example for no-SQL databases.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table to be created.
  * `options`?: `object`

       Though these options can be database specific, they are commonly just
            the following options.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `ifNotExists` | `boolean` | `false` | Add an `IF NOT EXISTS` clause to the create table statement. |

 **Return value**: `undefined`

   This method returns nothing.


<br>

### **<a id="method-dropTable"></a>method `SQLConnectionBase::dropTable`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `undefined`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L591)
Drop the table/bucket defined by `Model`.

 **Notes**:
   * Mythix ORM always refers to data-spaces as "tables", even though
   they might actually be "buckets" for example for no-SQL databases.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table to be dropped.
  * `options`?: `object`

       Though these options can be database specific, they are commonly just
            the following options.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `ifExists` | `boolean` | `false` | Add an `IF EXISTS` clause to the drop table statement. |
       | `cascade` | `boolean` | `true` | Add a `CASCADE` clause to the drop table statement (destroying rows in other tables defined by foreign key constraints). |

 **Return value**: `undefined`

   This method returns nothing.


<br>

### **<a id="method-enableForeignKeyConstraints"></a>method `SQLConnectionBase::enableForeignKeyConstraints`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`enable`: `boolean`,<br>)** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L568)
For databases that support it, enable or disable foreign key constraints.

 **Arguments**:
  * `enable`: `boolean`

       If `true`, enable foreign key constraints in the underlying database, otherwise
            disable foreign key constraints in the underlying database.


<br>

### **<a id="method-findAllFieldsFromFieldProjectionMap"></a>method `SQLConnectionBase::findAllFieldsFromFieldProjectionMap`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`projectionFieldMap`: `Map<string, string>` | `Array<string>`,<br>): Array<[Field](https://github.com/th317erd/mythix-orm/wiki/Field) | string>** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L196)
Given a `Map` or an `Array` from a projection field-set, find all matching
 projected fields through this connection, and return
 them as an array.

 **Arguments**:
  * `projectionFieldMap`: `Map<string, string>` | `Array<string>`

       A set of projected fields, as a `Map` or an `Array`. A `Map` type will usually be generated
            by [SQLQueryGeneratorBase.getProjectedFields](./SQLQueryGeneratorBase#user-content-method-getProjectedFields). The `Map` is expected
            to have fully qualified field names and expanded literal strings as keys, with
            the projected database fields (or literals) in database format for values. As
            an `Array` type, this should be a list of fully qualified field names, or expanded
            literals as values. An `Array` of field names is generally used when the `columns`
            from the database result are passed into this method.

 **Return value**: Array<[Field](https://github.com/th317erd/mythix-orm/wiki/Field) | string>

   All fields found from the projection `Map`. Any field that wasn't able to be
   found on this `connection` will instead just be returned as its raw `string` form.
   Any raw strings returned are likely literals, and so couldn't be matched to fields.
   However, they may not always be literals, but instead may be a custom field or field
   alias that the user requested on the projection.


<br>

### **<a id="method-generateSavePointName"></a>method `SQLConnectionBase::generateSavePointName`(): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L165)
Generate a `SAVEPOINT` name for use in sub-transactions.
 This will generate a UUID v4 ID, and then mutate it so
 that the name is SQL-safe. Finally, it will add an `SP`
 prefix to the `SAVEPOINT` name.

 **Return value**: `string`

   A random SQL-safe `SAVEPOINT` name.


<br>

### **<a id="method-getUpdateOrDeleteChangeCount"></a>method `SQLConnectionBase::getUpdateOrDeleteChangeCount`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryResult`: `any`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L546)
Parse the database-specific return value for an
 `UPDATE` or `DELETE` operation to retrieve the
 number of rows that were updated or deleted.

 **Notes**:
   * Each database driver should overload this method to
   properly parse the results of an `UPDATE` or `DELETE`
   statement to return the number of rows affected.

 **Arguments**:
  * `queryResult`: `any`

       The raw database response for an `UPDATE` or `DELETE` statement.

 **Return value**: `number`

   The number of rows that were affected by the operation.


<br>

### **<a id="method-isLimitSupportedInContext"></a>method `SQLConnectionBase::isLimitSupportedInContext`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L95)
This method is called (and often provided)
 by the underlying database driver to see
 if a `LIMIT` clause is allowed to appear in
 a given context/operation.

 **Arguments**:
  * `options`: `object`

       Driver specific options for the context.

 **Return value**: `boolean`


<br>

### **<a id="method-isOrderSupportedInContext"></a>method `SQLConnectionBase::isOrderSupportedInContext`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L109)
This method is called (and often provided)
 by the underlying database driver to see
 if an `ORDER BY` clause is allowed to appear in
 a given context/operation.

 **Arguments**:
  * `options`: `object`

       Driver specific options for the context.

 **Return value**: `boolean`


<br>

### **<a id="method-prepareArrayValuesForSQL"></a>method `SQLConnectionBase::prepareArrayValuesForSQL`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`array`: `Array<any>`,<br>): `Array<any>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L139)
Prepare an array of values for use in an `IN` statement.
 This method will flatten the provided array, and then
 will filter out all non-primitive values from the array.
 Only `null`, `boolean`, `number`, `bigint`, and `string`
 values will remain in the resulting array. The array is
 also reduced to only unique values, with duplicates removed.

 **Arguments**:
  * `array`: `Array<any>`

       The array to flatten, filter, and remove duplicates from.

 **Return value**: `Array<any>`

   Return a copy of the array provided, after being flattened, filtered,
   and duplicates removed.


<br>

### **<a id="method-queryResultRowsToRawData"></a>method `SQLConnectionBase::queryResultRowsToRawData`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`result`: `{ rows: Array<any>; columns: Array<string>; }`,<br>): `Array<object>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L835)
Convert the raw `{ rows: Array<any>; columns: Array<string>; }` results
 from a database into an array of mapped objects.

 This method simply takes the rows and columns reported by the database
 for a `SELECT` operation, and maps them to objects, where each key is
 a column name, and each value is a column from one of the returned rows.

 **Arguments**:
  * `result`: `{ rows: Array<any>; columns: Array<string>; }`

       The raw results as returned by the database.

 **Return value**: `Array<object>`

   The raw results from the database, with each row mapped to an object.


<br>

### **<a id="method-updateModelsFromResults"></a>method `SQLConnectionBase::updateModelsFromResults`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`storedModels`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)>,<br>&nbsp;&nbsp;&nbsp;&nbsp;`results`: `{ rows: Array<any>; columns: Array<string>; }`,<br>): Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)>** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-connection-base.js#L508)
Take the `{ rows: Array<any>; columns: Array<string>; }` result from
 the database for a `RETURNING` statement, and update the effected models
 with the results.

 This is used by `UPDATE` and `INSERT` statements to sync model attributes
 with the database update/insert operation that just took place.

 This will also set all models provided to the call as "persisted".

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model class of the array of `storedModels` that are being operated upon.
  * `storedModels`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)>

       The models that were just persisted.
  * `results`: `{ rows: Array<any>; columns: Array<string>; }`

       The raw results from the database, used to update all persisted models.

 **Return value**: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)>

   Return `storedModels`, with each model being updated with the returned results
   from the database, and each model marked as "persisted".


<br>



<br>



