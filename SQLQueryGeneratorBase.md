# class `SQLQueryGeneratorBase` extends [QueryGeneratorBase](https://github.com/th317erd/mythix-orm/wiki/QueryGeneratorBase) [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L24)

The "base" SQL generator for all SQL-type databases.

 This class is used to generate SQL statements for the
 underlying SQL database. Database drivers can and often
 will create their own class that extends from this class.


### **<a id="method-_averageLiteralToString"></a>method `SQLQueryGeneratorBase::_averageLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [AverageLiteral](https://github.com/th317erd/mythix-orm/wiki/AverageLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L474)
Convert an [AverageLiteral](https://github.com/th317erd/mythix-orm/wiki/AverageLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [AverageLiteral](https://github.com/th317erd/mythix-orm/wiki/AverageLiteral)

       The [AverageLiteral](https://github.com/th317erd/mythix-orm/wiki/AverageLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-_collectRemoteReturningFields"></a>method `SQLQueryGeneratorBase::_collectRemoteReturningFields`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2937)
Iterate all fields of the provided `Model`, and
 collect and return all fields that have a `defaultValue`
 with the `remote` flag set. The `remote` flag on
 the `defaultValue` of a field tells Mythix ORM that the
 default value is provided by the database itself. This
 would be the case for example for `AUTOINCREMENT` ids,
 and for `NOW()` date columns--among others.

 Any field that is marked with a `remote` default (a value
 provided by the database itself) should always be part of any
 `RETURNING` clause in-play, so this method is used to ensure
 all `remote` fields are part of the `RETURNING` clause.
 See [Helpers](https://github.com/th317erd/mythix-orm/wiki/Helpers) in
 the Mythix ORM documentation for a better explanation of "remote" fields
 and flags.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model whose "remote" fields should be collected.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `Array<string>`

   Return an array of escaped column names for direct use on
   a `RETURNING` clause. If the provided `Model` has no "remote"
   fields, then an empty array will be returned.


<br>

### **<a id="method-_countLiteralToString"></a>method `SQLQueryGeneratorBase::_countLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [CountLiteral](https://github.com/th317erd/mythix-orm/wiki/CountLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L506)
Convert an [CountLiteral](https://github.com/th317erd/mythix-orm/wiki/CountLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [CountLiteral](https://github.com/th317erd/mythix-orm/wiki/CountLiteral)

       The [CountLiteral](https://github.com/th317erd/mythix-orm/wiki/CountLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-_distinctLiteralToString"></a>method `SQLQueryGeneratorBase::_distinctLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [DistinctLiteral](https://github.com/th317erd/mythix-orm/wiki/DistinctLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L542)
Convert an [DistinctLiteral](https://github.com/th317erd/mythix-orm/wiki/DistinctLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [DistinctLiteral](https://github.com/th317erd/mythix-orm/wiki/DistinctLiteral)

       The [DistinctLiteral](https://github.com/th317erd/mythix-orm/wiki/DistinctLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-_fieldLiteralToString"></a>method `SQLQueryGeneratorBase::_fieldLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [FieldLiteral](https://github.com/th317erd/mythix-orm/wiki/FieldLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L588)
Convert an [FieldLiteral](https://github.com/th317erd/mythix-orm/wiki/FieldLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [FieldLiteral](https://github.com/th317erd/mythix-orm/wiki/FieldLiteral)

       The [FieldLiteral](https://github.com/th317erd/mythix-orm/wiki/FieldLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-_getLiteralAlias"></a>method `SQLQueryGeneratorBase::_getLiteralAlias`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: inherits from [LiteralBase](https://github.com/th317erd/mythix-orm/wiki/LiteralBase),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L443)
Get an `AS` projection alias for the literal being stringified,
 but only if a projection alias is applicable.

 If the literal is a "sub-field" (i.e. the `FieldLiteral` in `new CountLiteral(new FieldLiteral(...))`)
 then don't return a projection alias (i.e. the alias needs to be on `CountLiteral` in this example, not
 on the sub-field `FieldLiteral`).

 Also don't return an alias if the `noProjectionAliases` `options` is set to `true`. This might
 be the case for example if we are "projecting" the literal for an `ORDER BY` clause.

 **Arguments**:
  * `literal`: inherits from [LiteralBase](https://github.com/th317erd/mythix-orm/wiki/LiteralBase)

       The literal that is being stringified.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |

 **Return value**: `string`

   An empty string if a field alias isn't allowed, or an ` AS ...` postfix string
   to apply to the stringified `literal` provided if an alias is allowed and requested.


<br>

### **<a id="method-_maxLiteralToString"></a>method `SQLQueryGeneratorBase::_maxLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [MaxLiteral](https://github.com/th317erd/mythix-orm/wiki/MaxLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L617)
Convert an [MaxLiteral](https://github.com/th317erd/mythix-orm/wiki/MaxLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [MaxLiteral](https://github.com/th317erd/mythix-orm/wiki/MaxLiteral)

       The [MaxLiteral](https://github.com/th317erd/mythix-orm/wiki/MaxLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-_minLiteralToString"></a>method `SQLQueryGeneratorBase::_minLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [MinLiteral](https://github.com/th317erd/mythix-orm/wiki/MinLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L649)
Convert an [MinLiteral](https://github.com/th317erd/mythix-orm/wiki/MinLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [MinLiteral](https://github.com/th317erd/mythix-orm/wiki/MinLiteral)

       The [MinLiteral](https://github.com/th317erd/mythix-orm/wiki/MinLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-_sumLiteralToString"></a>method `SQLQueryGeneratorBase::_sumLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [SumLiteral](https://github.com/th317erd/mythix-orm/wiki/SumLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L681)
Convert an [SumLiteral](https://github.com/th317erd/mythix-orm/wiki/SumLiteral) to
 a string for use in the underlying database.

 **Arguments**:
  * `literal`: [SumLiteral](https://github.com/th317erd/mythix-orm/wiki/SumLiteral)

       The [SumLiteral](https://github.com/th317erd/mythix-orm/wiki/SumLiteral) to stringify.
  * `options`?: `object`

       Options for the operation. Listed below are the common options for all literals. There may also be
            literal or connection specific options that can be supplied.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `isSubField` | `boolean` | `false` | If `true`, the engine is reporting that this is a "sub-field", or literal inside a literal... if this is the case, then don't return an `AS` field alias. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, the engine is reporting that this is part of the query that shouldn't have field aliases, such as an `ORDER BY` clause. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The literal provided, stringified for use in the underlying database.


<br>

### **<a id="method-formatLikeValue"></a>method `SQLQueryGeneratorBase::formatLikeValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `QueryConditionContext`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L865)
Format a `LIKE` or `NOT LIKE` value.

 Mythix ORM requires that `%` and `_` characters be used for
 wildcard characters in `LIKE` and `NOT_LIKE` operations. This is to
 create a unified standard for `LIKE` operations across databases.
 If the underlying database uses different wildcard characters for
 a `LIKE` operation, then it is required to convert them to its native
 format here in this method.

 **Interface**:
  * ```typescript
    interface QueryConditionContext {
      queryPart: object; // The "operation frame" or "operation context" for this condition
      field: Field; // The field for this conditional operator
      sqlOperator: string; // The SQL operator that matches "operator" in the given context
      operator: string; // The QueryEngine operator for this condition, i.e. "EQ"
      value: any; // The conditional operator's value (right-hand-side value)
    }
    ```

 **Arguments**:
  * `context`: `QueryConditionContext`

       The "conditional operator" context for this `LIKE` or `NOT LIKE` condition.

 **Return value**: `string`

   By default simply return `context.value`. Other database drivers may
   format `context.value` before returning it, in a format suitable for
   the underlying database.


<br>

### **<a id="method-generateAddColumnStatement"></a>method `SQLQueryGeneratorBase::generateAddColumnStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3405)
Generate an `ALTER TABLE ... ADD COLUMN` statement.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to add to the database.
  * `options`?

       Options for the operation. Though these might contain
            database specific options, generic options that should
            work for most databases are:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `ifNotExists` | `boolean` | `false` | If `true`, then add an `IF NOT EXISTS` clause to the `ALTER TABLE` statement. |

 **Return value**: `string`

   An `ALTER TABLE ... ADD COLUMN` statement to add the column specified
   by the provided `field`.


<br>

### **<a id="method-generateAlterColumnChangePrimaryKeyConstraintStatement"></a>method `SQLQueryGeneratorBase::generateAlterColumnChangePrimaryKeyConstraintStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3232)
Generate an `ALTER TABLE` statement to add or remove
 a `PRIMARY KEY` constraint on the specified `field`.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to add or remove the constraint from in the database.
  * `newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object containing an `primaryKey` property, or a `Field` instance
            containing a `primaryKey` property. If `true`, then a `PRIMARY KEY` constraint
            will be added. If `false`, then any `PRIMARY KEY` constraint will be dropped.
  * `options`?

       Options for the operation.

 **Return value**: `string`

   An `ALTER TABLE` statement to add or remove the `PRIMARY KEY` constraint
   of the specified `field`.


<br>

### **<a id="method-generateAlterColumnChangeTypeStatement"></a>method `SQLQueryGeneratorBase::generateAlterColumnChangeTypeStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newFieldType`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3207)
Generate an `ALTER TABLE` statement to change the
 type of the `field` specified.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to change the type on in the database.
  * `newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object or a `Field` instance defining how the field is being altered.
            This argument is not used by this method, but is passed through when calling
            other alter table generators.
  * `newFieldType`: `string`

       The new type to change the field/column to. This must be a raw type that
            the underlying database supports, in database format.
  * `options`?

       Options for the operation.

 **Return value**: `string`

   An `ALTER TABLE ... ALTER COLUMN ... SET DATA TYPE` statement to alter
   the column's data type.


<br>

### **<a id="method-generateAlterColumnChangeUniqueConstraintStatement"></a>method `SQLQueryGeneratorBase::generateAlterColumnChangeUniqueConstraintStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3260)
Generate an `ALTER TABLE` statement to add or remove
 a `UNIQUE` constraint on the specified `field`.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to add or remove the constraint from in the database.
  * `newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object containing an `unique` property, or a `Field` instance
            containing a `unique` property. If `true`, then a `UNIQUE` constraint
            will be added. If `false`, then any `UNIQUE` constraint will be dropped.
  * `options`?

       Options for the operation.

 **Return value**: `string`

   An `ALTER TABLE` statement to add or remove a `UNIQUE` constraint
   of the specified `field`.


<br>

### **<a id="method-generateAlterColumnRenameStatement"></a>method `SQLQueryGeneratorBase::generateAlterColumnRenameStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3122)
Generate an `ALTER TABLE ... RENAME COLUMN` statement.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to rename in the database.
  * `newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object containing a `columnName` or `fieldName` properties, or a `Field` instance
            containing a `columnName` or `fieldName`. This will be used as the new name
            of the column.
  * `options`?

       Options for the operation.

 **Return value**: `string`

   An `ALTER TABLE` statement to rename the column specified
   by the provided `field`.


<br>

### **<a id="method-generateAlterColumnSetDefaultStatement"></a>method `SQLQueryGeneratorBase::generateAlterColumnSetDefaultStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newDefaultValue`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3176)
Generate an `ALTER TABLE` statement to add or remove
 a `DEFAULT` value for the specified `field`.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to add or remove the `DEFAULT` value from in the database.
  * `newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object or a `Field` instance defining how the field is being altered.
            This argument is not used by this method, but is passed through when calling
            other alter table generators.
  * `newDefaultValue`: `any`

       The new `DEFAULT` value to apply to the column. If this argument is `undefined`,
            then any `DEFAULT` value applied to the column will be dropped. This value must
            already be escaped and ready for the underlying database to consume.
  * `options`?

       Options for the operation.

 **Return value**: `string`

   An `ALTER TABLE ... ALTER COLUMN ... DROP | SET DEFAULT` statement to add or set
   a `DEFAULT` value for this column.


<br>

### **<a id="method-generateAlterColumnSetOrDropNullConstraintStatement"></a>method `SQLQueryGeneratorBase::generateAlterColumnSetOrDropNullConstraintStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3147)
Generate an `ALTER TABLE` statement to add or remove
 a `NOT NULL` constraint on the specified `field`.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to add or remove the constraint from in the database.
  * `newField`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object containing an `allowNull` property, or a `Field` instance
            containing a `allowNull` property. If `true`, then a `NOT NULL` constraint
            will be added. If `false`, then any `NOT NULL` constraint will be dropped.
  * `options`?

       Options for the operation.

 **Return value**: `string`

   An `ALTER TABLE` statement to add or remove the `NOT NULL` constraint
   of the specified `field`.


<br>

### **<a id="method-generateAlterColumnStatements"></a>method `SQLQueryGeneratorBase::generateAlterColumnStatements`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newFieldAttributes`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3294)
Generate multiple `ALTER TABLE` statements to change the
 `field` provided to match the `newFieldAttributes` provided.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to alter in the database.
  * `newFieldAttributes`: `object` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A raw object containing field properties, or a `Field` instance. Any differing
            properties between these two "fields" will generate an `ALTER TABLE` statement
            for that difference. For example, if the `columnName` between both "fields" is
            different, then an `ALTER TABLE` statement will be generated to change the column's
            name. Properties that are checked for differences are: `primaryKey`, `unique`, `index`,
            `columnName` & `fieldName`, `allowNull`, `type`, and `defaultValue`. If any of these
            differ between the two provided "fields", then an `ALTER TABLE` statement will be generated
            to update the column to match the new properties of `newFieldAttributes`.
  * `options`?

       Options for the operation.

 **Return value**: `Array<string>`

   Multiple `ALTER TABLE` statements to alter the specified `field`
   to match the new properties defined by `newFieldAttributes`. If
   no changes are detected, then an empty array will be returned instead.


<br>

### **<a id="method-generateAlterTableStatement"></a>method `SQLQueryGeneratorBase::generateAlterTableStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`newModelAttributes`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3068)
Generate an `ALTER TABLE` statement
 to rename the table.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table being altered.
  * `newModelAttributes`: `object`

       An object that contains a `tableName` key for the new table name.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `Array<string>`

   An array of `ALTER TABLE` statements to change the table's name. For
   most databases this will probably only be a single statement.


<br>

### **<a id="method-generateColumnDeclarationStatement"></a>method `SQLQueryGeneratorBase::generateColumnDeclarationStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2314)
Generate a column definition for use inside a `CREATE TABLE`
 statement, or an `ALTER TABLE` statement. The generated
 column definition will include any `DEFAULT` defined, as well
 as any constraints that should be applied to the column, and
 will define at least the column's name and type.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table the column definition is for.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field that defines the column whose definition is being generated.
  * `options`?: `object`

       Options for the operation. These are simply passed off to other generate
            methods that are used internally, such as [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#user-content-method-getEscapedColumnName),
            and [Type.toConnectionType](https://github.com/th317erd/mythix-orm/wiki/Type#method-toConnectionType)
            for stringifying the column's type. There may be connection-specific options that
            can be supplied as well.

 **Return value**: `string`

   A fully formatted "column definition" statement, for use in
   a `CREATE TABLE` or `ALTER TABLE` statement. i.e. `"id" BIGINT PRIMARY KEY AUTOINCREMENT`.


<br>

### **<a id="method-generateColumnIndexes"></a>method `SQLQueryGeneratorBase::generateColumnIndexes`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2080)
Generate zero or more `CREATE INDEX` statements,
 using `field.index` to generate the statements.

 A [Field](https://github.com/th317erd/mythix-orm/wiki/Field) in Mythix ORM
 can have an `index` property (see [Field.index](https://github.com/th317erd/mythix-orm/wiki/Field#property-index))
 that defines the indexes to be created for the field. A `true` value is short for
 "index this field". Other field names in the `index` array mean
 "index this field combined with the fields specified, creating a combined index".

 This method will turn the `index` property on the provided `field` into one or more `CREATE INDEX`
 statements. If the `index` property on the `field` is falsy, or empty, then an empty array
 will be returned instead.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that owns the `field` provided.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to generate indexes for, using the `index` property of this field.
  * `options`?: `object`

       Options for the operation. These options are passed off to [SQLQueryGeneratorBase.generateCreateIndexStatement](./SQLQueryGeneratorBase#user-content-method-generateCreateIndexStatement)
            to generate each `CREATE INDEX` statement.

 **Return value**: `Array<string>`

   Return an array of `CREATE INDEX` statements. If the `index` property on the provided
   `field` is falsy or empty, then an empty array will be returned instead.


<br>

### **<a id="method-generateConditionPostfix"></a>method `SQLQueryGeneratorBase::generateConditionPostfix`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `QueryConditionContext`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L895)
Generate an optional postfix for any given conditional operator.

 This might be used by any given underlying database should it need
 it. It is most commonly used by `LIKE` conditional operators to tag
 on an `ESCAPE` clause, specifying the escape character for the `LIKE`
 operator. However, it may be used for any operator where the database
 needs a "postfix" for the condition.

 **Interface**:
  * ```typescript
    interface QueryConditionContext {
      queryPart: object; // The "operation frame" or "operation context" for this condition
      field: Field; // The field for this conditional operator
      sqlOperator: string; // The SQL operator that matches "operator" in the given context
      operator: string; // The QueryEngine operator for this condition, i.e. "EQ"
      value: any; // The conditional operator's value (right-hand-side value)
    }
    ```

 **Arguments**:
  * `context`: `QueryConditionContext`

       The "conditional operator" context for the current operator being generated.

 **Return value**: `string`

   By default, simply return an empty string, meaning that there is no postfix
   for the condition being generated. Optionally, the database driver can return any postfix
   for the conditional operator being generated.


<br>

### **<a id="method-generateCreateIndexStatement"></a>method `SQLQueryGeneratorBase::generateCreateIndexStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`indexFieldNames`: `Array<string>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1950)
Generate a `CREATE INDEX` statement.

 This will generate a `CREATE INDEX` statement, indexing
 all fields (columns) provided. If a single field name is
 provided, then a `CREATE INDEX` statement for a single column
 will be generated. If more than one field name is provided, then
 a `CREATE INDEX` statement for a combo-index (indexing across more
 than one column at once) will be generated instead.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model to use for the table to index on. This model should also be
            the model that owns all fields to be indexed. It isn't possible to index
            columns across different tables, so the fields provided must all be from
            this same `Model`.
  * `indexFieldNames`: `Array<string>`

       The field names that will be used to create the single or combo index. A
            single field name will generate a statement for a single column, whereas
            more than one field name will generate a statement for a combo-index that
            indexes all columns requested. These can be fully qualified field names, but
            they don't have to be, since the owning `Model` is already known. If fully qualified
            field names are used, then the model name for each field must match the `Model`
            provided (making it pointless to use fully qualified field names).
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `concurrently` | `boolean` | `false` | If `true`, then add a `CONCURRENTLY` clause to the `CREATE INDEX` statement (if the database supports it). |
       | `ifNotExists` | `boolean` | `false` | If `true`, then add an `IF NOT EXISTS` clause to the `CREATE INDEX` statement. |

 **Return value**: `string`

   Return a fully formatted `CREATE INDEX` statement for the fields (columns)
   requested. An empty string will be returned if `indexFieldNames` is empty,
   or contains no valid field names.


<br>

### **<a id="method-generateCreateTableStatement"></a>method `SQLQueryGeneratorBase::generateCreateTableStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2369)
Generate a full `CREATE TABLE` statement using
 the provided `Model` and its fields.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table being created.
  * `options`?: `object`

       Options for the operation. Though these might contain connection-specific
            options, the following options are common across all connections:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `ifNotExists` | `boolean` | `false` | If `true`, then add an `IF NOT EXISTS` clause to the `CREATE TABLE` statement. |

 **Return value**: `string`

   Return a fully formatted `CREATE TABLE` statement, to create
   the table defined by the provided `Model`.

 **See also**: [SQLQueryGeneratorBase.generateColumnDeclarationStatement](./SQLQueryGeneratorBase#user-content-method-generateColumnDeclarationStatement), [SQLQueryGeneratorBase.generateCreateTableStatementInnerTail](./SQLQueryGeneratorBase#user-content-method-generateCreateTableStatementInnerTail)



<br>

### **<a id="method-generateCreateTableStatementInnerTail"></a>method `SQLQueryGeneratorBase::generateCreateTableStatementInnerTail`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2219)
Generate an "inner tail" for a `CREATE TABLE`
 statement.

 An "inner tail" is the trailing part of the `CREATE TABLE`
 statement that is still inside the parenthesis of the statement,
 after any columns have been defined. For example:
 ```sql
 CREATE TABLE table_name (
   column1 datatype(length) column_contraint,
   column2 datatype(length) column_contraint,
   ... // <---- this is the "inner tail"
 );

 ... // <---- this is the "outer tail"
 ```

 This is often database specific, and by default will be
 used to generate any foreign key constraints used by columns
 in the table.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table being created.
  * `options`?: `object`

       Any options for the `CREATE TABLE` operation being carried out.

 **Return value**: `Array<string>`

   Return an "inner tail" for the `CREATE TABLE` statement, or an empty
   array if there should be no "inner tail". An array of SQL statements
   is returned by this method, which will be added to the `CREATE TABLE`
   statement (inside its parenthesis).

 **See also**: [SQLQueryGeneratorBase.generateForeignKeyConstraint](./SQLQueryGeneratorBase#user-content-method-generateForeignKeyConstraint)



<br>

### **<a id="method-generateCreateTableStatementOuterTail"></a>method `SQLQueryGeneratorBase::generateCreateTableStatementOuterTail`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2273)
Generate an "outer tail" for a `CREATE TABLE`
 statement.

 An "outer tail" is the trailing part of the `CREATE TABLE`
 statement that is outside the parenthesis of the statement,
 after the column list. For example:
 ```sql
 CREATE TABLE table_name (
   column1 datatype(length) column_contraint,
   column2 datatype(length) column_contraint,
   ... // <---- this is the "inner tail"
 );

 ... // <---- this is the "outer tail"
 ```

 This is often database specific, and by default will be
 used to generate any `CREATE INDEX` statements for columns
 that have indexes.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table being created.
  * `options`?: `object`

       Any options for the `CREATE TABLE` operation being carried out.

 **Return value**: `Array<string>`

   Return an "outer tail" for the `CREATE TABLE` statement, or an empty
   array if there should be no "outer tail". An array of SQL statements
   is returned by this method, which will either be added to the `CREATE TABLE`
   statement, or executed separately after the `CREATE TABLE` statement is
   executed--depending on the underlying database.

 **See also**: [SQLQueryGeneratorBase.generateColumnIndexes](./SQLQueryGeneratorBase#user-content-method-generateColumnIndexes)



<br>

### **<a id="method-generateDeleteStatement"></a>method `SQLQueryGeneratorBase::generateDeleteStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`modelsOrQueryEngine`?: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model) | [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2847)
Generate a `DELETE` statement to delete rows from
 the table defined by `Model`, either by using a
 query provided by the user, or by generating a query
 based on the provided model instances. If no query
 or model instances are provided, then generate a
 `DELETE` statement that will delete every row from
 the table, truncating the table.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model class defining the table that is being deleted from.
  * `modelsOrQueryEngine`?: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model) | [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       Model instance(s) to delete, or a query engine specifying which rows to delete.
            If model instances are provided, then their primary key field will be used to
            create a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)
            used to delete those specific primary keys from the database. If the `Model` provided
            has no primary key field, then an exception will be thrown, as deleting model instances
            this way requires the model have a primary key field. If your model has no primary key
            field, then it is required that the user generate their own query to select which rows
            to delete from the underlying table. Instead of provided model instances, the user
            can provide a raw [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) instance
            that will be used to select which rows to delete instead. If neither is provided, then
            the entire table will be truncated.
  * `options`?: `object`

       Options for the operation. These are simply passed through to any sub-calls
            this method makes internally.

 **Return value**: `string`

   Return a fully formatted `DELETE` statement to delete rows from the
   table defined by the provided `Model`. If no model instances or [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)
   are provided, then a simple `DELETE FROM "table_name";` statement will be
   generated, truncating the entire table. If model instances or a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)
   are provided, then a `DELETE` statement in the form of
   `DELETE FROM "table_name" WHERE EXISTS(SELECT ...)` will be returned,
   selecting which rows to delete with the provided query.


<br>

### **<a id="method-generateDeleteStatementReturningClause"></a>method `SQLQueryGeneratorBase::generateDeleteStatementReturningClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`pkField`: `undefined` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`escapedColumnName`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2805)
Generate a `RETURNING` clause for a `DELETE` statement.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model class defining the table that is being deleted from.
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine being used to specify which rows to delete.
  * `pkField`: `undefined` | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The primary key field of the provided `Model`, if it has one. If the model has
            no primary key field, then this will be `undefined`.
  * `escapedColumnName`: `string`

       The full column name (usually including the table name) of the column to use for the `RETURNING`
            clause. If the provided `Model` has a primary key field, then this should be that column name
            (though the name might be an alias of that column name, depending on how the `DELETE` statement
            is generated). If the provided `Model` has no primary key field, then this will be `*`.
            This column name might differ from the field's column name, because the `DELETE` statement
            might be constructed such that an alias name is needed for the column name.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   Return a `RETURNING` clause to apply to the end of a `DELETE` statement. If
   `escapedColumnName` is empty, then an empty string will be returned.


<br>

### **<a id="method-generateDropColumnStatement"></a>method `SQLQueryGeneratorBase::generateDropColumnStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3100)
Generate an `ALTER TABLE ... DROP COLUMN` statement.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to drop from the database.
  * `options`?

       Options for the operation. Though these might contain
            database specific options, generic options that should
            work for most databases are:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `ifExists` | `boolean` | `false` | If `true`, then add an `IF EXISTS` clause to the `ALTER TABLE` statement. |
       | `cascade` | `boolean` | `true` | If `true`, then add a `CASCADE` clause to the `ALTER TABLE` statement. |

 **Return value**: `string`

   An `ALTER TABLE` statement to drop the column specified
   by the provided `field`.


<br>

### **<a id="method-generateDropIndexStatement"></a>method `SQLQueryGeneratorBase::generateDropIndexStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`indexFieldNames`: `Array<string>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2022)
Generate a `DROP INDEX` statement.

 This will generate a `DROP INDEX` statement, using the provided
 `indexFieldNames` to generate the name of the index to be dropped.
 The provided `indexFieldNames` are passed off to [SQLQueryGeneratorBase.generateIndexName](./SQLQueryGeneratorBase#user-content-method-generateIndexName)
 to get the name of the index to drop.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model to use for the table to index on. This model should also be
            the model that owns all fields to be indexed. It isn't possible to index
            columns across different tables, so the fields provided must all be from
            this same `Model`.
  * `indexFieldNames`: `Array<string>`

       The field names that will be used to create the single or combo index. A
            single field name will generate a statement for a single column, whereas
            more than one field name will generate a statement for a combo-index that
            indexes all columns requested. These can be fully qualified field names, but
            they don't have to be, since the owning `Model` is already known. If fully qualified
            field names are used, then the model name for each field must match the `Model`
            provided (making it pointless to use fully qualified field names).
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `concurrently` | `boolean` | `false` | If `true`, then add a `CONCURRENTLY` clause to the `DROP INDEX` statement (if the database supports it). |
       | `ifExists` | `boolean` | `false` | If `true`, then add an `IF EXISTS` clause to the `DROP INDEX` statement. |
       | `cascade` | `boolean` | `true` | If `true`, then add a `CASCADE` clause to the `DROP INDEX` statement (if the database supports it). |

 **Return value**: `string`

   Return a fully formatted `DROP INDEX` statement for the fields (columns)
   requested. An empty string will be returned if `indexFieldNames` is empty,
   or contains no valid field names. [SQLQueryGeneratorBase.generateIndexName](./SQLQueryGeneratorBase#user-content-method-generateIndexName) is called
   with the provided `indexFieldNames` to generate the name of the index that should
   be dropped.

 **See also**: [SQLQueryGeneratorBase.generateIndexName](./SQLQueryGeneratorBase#user-content-method-generateIndexName)



<br>

### **<a id="method-generateDropTableStatement"></a>method `SQLQueryGeneratorBase::generateDropTableStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2115)
Generate a `DROP TABLE` statement.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table to be dropped.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `ifExists` | `boolean` | `false` | If `true`, then add an `IF EXISTS` clause to the `DROP TABLE` statement. |

 **Return value**: `string`

   Return a fully formatted `DROP TABLE` statement, using the `Model` provided
   to define which table should be dropped.


<br>

### **<a id="method-generateForeignKeyConstraint"></a>method `SQLQueryGeneratorBase::generateForeignKeyConstraint`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`type`: [ForeignKeyType](https://github.com/th317erd/mythix-orm/wiki/ForeignKeyType),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2152)
Generate foreign key constraints for a column
 in a `CREATE TABLE` statement.

 This method will generate database specific syntax
 for foreign key constraints to apply to a column
 in a `CREATE TABLE` statement.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to generate foreign key constraints for. This field should
            have a [ForeignKeyType](https://github.com/th317erd/mythix-orm/wiki/ForeignKeyType)
            `type`.
  * `type`: [ForeignKeyType](https://github.com/th317erd/mythix-orm/wiki/ForeignKeyType)

       The `type` of the `field` provided, which should always be a [ForeignKeyType](https://github.com/th317erd/mythix-orm/wiki/ForeignKeyType).
  * `options`?: `object`

       Options for the operation. These options are simply passed through to any
            [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#user-content-method-getEscapedColumnName), or [SQLQueryGeneratorBase.getEscapedTableName](./SQLQueryGeneratorBase#user-content-method-getEscapedTableName)
            calls that are made internally by this method.

 **Return value**: `string`

   A database specific string for defining foreign key constraints for a column.
   Any `ON DELETE` or `ON UPDATE` clauses will be generated from the `onDelete`
   and `onUpdate` properties set on the [ForeignKeyType](https://github.com/th317erd/mythix-orm/wiki/ForeignKeyType)
   `type` for the field.


<br>

### **<a id="method-generateFromTableOrTableJoin"></a>method `SQLQueryGeneratorBase::generateFromTableOrTableJoin`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinType`: `string` | `null`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1018)
Generate a table join statement, such as
 `INNER JOIN "table_name"`, or a `FROM` statement
 if `joinType` is falsy, such as `FROM "table_name"`.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table for the operation.
  * `joinType`: `string` | `null`

       If a falsy value, then generate a `FROM "table_name"` statement, using
            the provided `Model` to know the table name. If a string, then this will
            be a join-type, such as `INNER JOIN`, which will be used instead of `FROM`,
            i.e. `INNER JOIN "table_name"`.
  * `options`?: `object`

       Options to provide to [SQLQueryGeneratorBase.getEscapedTableName](./SQLQueryGeneratorBase#user-content-method-getEscapedTableName) for the operation.

 **Return value**: `string`

   A `FROM "table_name"` statement, or a table join statement, such as
   `INNER JOIN "table_name"`.


<br>

### **<a id="method-generateGroupByAndHavingClause"></a>method `SQLQueryGeneratorBase::generateGroupByAndHavingClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1535)
Generate both a `GROUP BY` and `HAVING` clause
 together. If no `GROUP_BY` operation is set on the
 provided `queryEngine`, then nothing will be generated,
 and an empty string will be returned instead. The `HAVING`
 clause will be automatically skipped if there is no
 `GROUP_BY` operation to work off of.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the "group by" clause, and "having" conditions from.
  * `options`?: `object`

       Options for the operation. These options are simply passed through to the
            [SQLQueryGeneratorBase.generateGroupByClause](./SQLQueryGeneratorBase#user-content-method-generateGroupByClause) and [SQLQueryGeneratorBase.generateHavingClause](./SQLQueryGeneratorBase#user-content-method-generateHavingClause)
            internal calls this method makes.

 **Return value**: `string`

   A full `GROUP BY` clause, including any `HAVING` clause specified. An empty string
   will be returned if there is no `GROUP_BY` operation specified on the `queryEngine`
   provided.

 **See also**: [SQLQueryGeneratorBase.generateGroupByClause](./SQLQueryGeneratorBase#user-content-method-generateGroupByClause), [SQLQueryGeneratorBase.generateHavingClause](./SQLQueryGeneratorBase#user-content-method-generateHavingClause)



<br>

### **<a id="method-generateGroupByClause"></a>method `SQLQueryGeneratorBase::generateGroupByClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string` | `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1454)
Generate a `GROUP BY` clause, listing all columns
 to group by.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the "group by" fields from.
  * `options`?: `object`

       Options for the operation. Though these might be database specific, there are some
            common options that can be supplied to this method:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `rawGroupBy` | `boolean` | `false` | If `true`, then return the group by fields (and literals) as a raw Array instead of a comma-separated list of fields. |

 **Return value**: `string` | `Array<string>`

   If the `rawGroupBy` `options` is `false`, then return a fully completed `GROUP BY` clause,
   listing all the columns and literals to group by. If no "group by" has been specified by the query engine
   then return an empty string instead. If the `rawGroupBy` `options` is `true`,
   then return an array of the "group by" fields instead.


<br>

### **<a id="method-generateHavingClause"></a>method `SQLQueryGeneratorBase::generateHavingClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1507)
Generate a `HAVING` clause to be used in combination with a
 `GROUP BY` clause.

 This simple calls [SQLQueryGeneratorBase.generateSelectWhereConditions](./SQLQueryGeneratorBase#user-content-method-generateSelectWhereConditions)
 on the provided `queryEngine`, and if there is a result, wraps the conditions generated
 inside a `HAVING (...)` clause. If no conditions are generated, then an empty string will
 be returned instead.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the "group by" conditions from.
  * `options`?: `object`

       Options for the operation. These options are simply passed through to the
            [SQLQueryGeneratorBase.generateSelectWhereConditions](./SQLQueryGeneratorBase#user-content-method-generateSelectWhereConditions) call.

 **Return value**: `string`

   A `HAVING (...)` clause if conditions were found on the provided `queryEngine`, or
   an empty string if no conditions were found.

 **See also**: [SQLQueryGeneratorBase.generateSelectWhereConditions](./SQLQueryGeneratorBase#user-content-method-generateSelectWhereConditions)



<br>

### **<a id="method-generateIndexName"></a>method `SQLQueryGeneratorBase::generateIndexName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`indexFieldNames`: `Array<string>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1896)
Generate an index name for creating an index on
 one or more columns.

 This will take one or more field names from the `Model`
 provided and generate an index name for creating an index
 in the underlying database. This method can generate an index
 name for indexing a single column (if a single field name is provided),
 or it can generate an index name for indexing multiple columns
 as a "combo index".

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model to use for the table to index on. This model should also be
            the model that owns all fields to be indexed. It isn't possible to index
            columns across different tables, so the fields provided must all be from
            this same `Model`.
  * `indexFieldNames`: `Array<string>`

       The field names that will be used to create the single or combo index. A
            single field name will generate an index name for a single column, whereas
            more than one field name will generate an index name for a combo-index that
            indexes all columns requested. These can be fully qualified field names, but
            they don't have to be, since the owning `Model` is already known. If fully qualified
            field names are used, then the model name for each field must match the `Model`
            provided (making it pointless to use fully qualified field names).
  * `options`?: `object`

       Options for the operation. These are not used by this method, and instead are
            just provided for the user--should they overload this method and need the options.

 **Return value**: `string`

   Return an index name, in the format `'idx_tableName_column1_column2_column3_...'`. If
   the `indexFieldNames` provided is empty--or result in an empty set of field names after
   filtering out invalid field names--then an empty string will be returned instead.


<br>

### **<a id="method-generateInsertFieldValuesFromModel"></a>method `SQLQueryGeneratorBase::generateInsertFieldValuesFromModel`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`model`: [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `undefined` | `{ modelChanges: object; rowValues: string; }`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2428)
Generate a comma-separated list of values for
 use in an `INSERT` statement.

 Only "dirty" fields are inserted into the table, which might seem
 odd at first. However, Mythix ORM model instances have all (or most) their
 fields set to dirty when they are first instantiated, except fields
 such as auto-incrementing ids. This makes sense, because we would want
 to insert all columns for a given model instance, but not columns such
 as an auto-incrementing "id" that we would want the database to provide
 a value for. Any field on a model that should be inserted should already
 be marked "dirty", and any field that isn't dirty should instead be provided
 the "default value" that is already defined for the column.

 The `dirtyFields` option that can be provided is to provide the fields that
 are marked as dirty across **all** model instances being inserted (for bulk-inserts).
 If provide, this option will override the "dirty" fields reported by each model
 instance, since the values for insertion must be aligned across all rows.

 **Arguments**:
  * `model`: [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model instance to pull field values from. Only "dirty" values
            will be pulled from the model and compiled into output.
  * `options`?: `object`

       Options for the operation. Though these might contain connection-specific
            options, the following options are common across all connections:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `dirtyFields` | `Array<Field>` | `undefined` | If more than one row is being inserted, then define all columns being inserted for the operation. |

 **Return value**: `undefined` | `{ modelChanges: object; rowValues: string; }`

   Return `undefined` if no model instance is provided, or if the model
   instance is marked as "clean" (meaning no insert needs to happen).
   Otherwise, return an object with the shape: `{ modelChanges: object; rowValues: string; }`,
   where `modelChanges` is an object, where each key is a field name, and each value is the
   value that will be inserted into the database. `rowValues` is a string, that is a
   comma-separated list of all values to be inserted for this row.


<br>

### **<a id="method-generateInsertStatement"></a>method `SQLQueryGeneratorBase::generateInsertStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2573)
Generate an `INSERT` statement, for inserting
 one or more model instances into the database.

 **Notes**:
   * "clean" models will be skipped, and won't result
   in any output.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model class of all `models` being inserted.
  * `models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       An array of model instances, or a single model instance. These are the models
            that are being inserted into the database.
  * `options`: `object`

       Options for the operation.

 **Return value**: `string`

   If all models are clean, or no model instances are provided,
   then an empty string will be returned. Otherwise, a fully
   formatted `INSERT` statement will be returned.


<br>

### **<a id="method-generateInsertStatementTail"></a>method `SQLQueryGeneratorBase::generateInsertStatementTail`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2550)
Generate a "tail" for an `INSERT` statement.

 This method is provided to allow the connection
 itself for any given database to "tack on extra" to
 an `INSERT` statement. This is commonly used by databases
 to add on a `RETURNING` clause to the `INSERT` statement.
 However, its primary purpose is just to allow the engine
 (or the user via overloading) to add on any "extra" to
 an `INSERT` statement.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model class of all `models` being inserted.
  * `models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       An array of model instances, or a single model instance. These are the models
            that are being inserted into the database.
  * `options`: `object`

       Options for the operation.
  * `context`: `object`

       Useful information about the insert operation taking place. This is an
            object with the shape: `{ escapedTableName: string; modelChanges: Array<object>; dirtyFields: Array<Field>; }`.

 **Return value**: `string`

   Any "extra" SQL to add onto the end of the `INSERT` statement.
   Most connection drivers will usually use this for a `RETURNING` clause.


<br>

### **<a id="method-generateInsertValuesFromModels"></a>method `SQLQueryGeneratorBase::generateInsertValuesFromModels`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `undefined` | `{ modelChanges: Array<object>; values: string; }`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2495)
Generate multiple rows of comma-separated values for
 a bulk `INSERT` operation.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model class of all `models` being inserted.
  * `models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       An array of model instances, or a single model instance to generate insertion
            values for. Each model (if dirty) will have a single row created for it in the
            underlying database table defined by the provided `Model`.
  * `options`?: `object`

       Options for the operation. The only option that is really useful here is the
            `newlines` option. If `false`, then newlines won't be used to separate the rows
            of values. By default, newlines will be used to separate each row of values.

 **Return value**: `undefined` | `{ modelChanges: Array<object>; values: string; }`

   Return `undefined` if the provided `models` is empty. Otherwise,
   return an object with the shape `{ modelChanges: Array<object>; values: string; }`,
   where `modelChanges` are the fields being inserted for each model (key = field name, value = field value),
   and where `values` is the list of row-values to insert into the table, i.e.
   `(value1,value2,value3),(value1,value2,value3),...`.

 **See also**: [SQLQueryGeneratorBase.generateInsertFieldValuesFromModel](./SQLQueryGeneratorBase#user-content-method-generateInsertFieldValuesFromModel)



<br>

### **<a id="method-generateJoinOnTableQueryConditions"></a>method `SQLQueryGeneratorBase::generateJoinOnTableQueryConditions`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinInfos`: `Array<TableJoinInformation>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1087)
Take the join table information from a call to
 [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#user-content-method-getJoinTableInfoFromQueryContexts)
 and generate all table-join conditions for the two
 tables being joined.

 The will generate one or more conditions for the table-join,
 using `AND` or `OR` to combine the conditions.
 For example, this might generate the following SQL code:
 `INNER JOIN "roles" ON "users"."id" = "roles"."userID" OR "users"."fullName" = "roles"."userFullName"`.

 **Arguments**:
  * `joinInfos`: `Array<TableJoinInformation>`

       All collected table-join information for joining tables. The join table
            information at index zero `joinInfos[0]` is the table being joined against,
            which is commonly the "root model" of the query... but it doesn't have to be.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   The full list of conditions for joining the tables together, i.e.
   `INNER JOIN "roles" ON "users"."id" = "roles"."userID" OR "users"."fullName" = "roles"."userFullName"`.

 **See also**: [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#user-content-method-getJoinTableInfoFromQueryContexts)



<br>

### **<a id="method-generateLimitClause"></a>method `SQLQueryGeneratorBase::generateLimitClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`limit`: `number` | `Literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1567)
Generate a `LIMIT` clause.

 **Arguments**:
  * `limit`: `number` | `Literal`

       If `limit` is a literal, simply stringify and return it. Otherwise, if `limit`
            is a `number`, generate a `LIMIT` clause and return it, using the `limit` provided.
  * `options`?: `object`

       Options for the operation. These are passed to `toString` for stringifying literals.

 **Return value**: `string`

   A `LIMIT` clause to apply to the query.


<br>

### **<a id="method-generateOffsetClause"></a>method `SQLQueryGeneratorBase::generateOffsetClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`offset`: `number` | `Literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1585)
Generate an `OFFSET` clause.

 **Arguments**:
  * `offset`: `number` | `Literal`

       If `offset` is a literal, simply stringify and return it. Otherwise, if `offset`
            is a `number`, generate an `OFFSET` clause and return it, using the `offset` provided.
  * `options`?: `object`

       Options for the operation. These are passed to `toString` for stringifying literals.

 **Return value**: `string`

   An `OFFSET` clause to apply to the query.


<br>

### **<a id="method-generateOrderClause"></a>method `SQLQueryGeneratorBase::generateOrderClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string` | `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1377)
Generate an `ORDER BY` clause, listing all columns
 and their sort-direction.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the "order by" fields from.
  * `options`?: `object`

       Options for the operation. Though these might be database specific, there are some
            common options that can be supplied to this method:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `onlyProjectedFields` | `boolean` | `true` | If `true`, then only list fields that are also in the projection. |
       | `projectionFields` | `Map<string, object>` | Result of `getProjectedFields` | The fields that have been projected, to be used in combination with the `onlyProjectedFields` option. |
       | `rawOrder` | `boolean` | `false` | If `true`, then return the order fields (and literals) as a raw Array instead of a comma-separated list of fields. |
       | `reverseOrder` | `boolean` | `false` | If `true`, then reverse the sort order of all fields. |

 **Return value**: `string` | `Array<string>`

   If the `rawOrder` `options` is `false`, then return a fully completed `ORDER BY` clause,
   listing all the fields and their sort order. If no order has been specified by the query engine
   (or the connection), then return an empty string instead. If the `rawOrder` `options` is `true`,
   then return an array of the ordered fields instead.


<br>

### **<a id="method-generateReturningClause"></a>method `SQLQueryGeneratorBase::generateReturningClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2989)
Generate a `RETURNING` clause for `UPDATE`
 and `INSERT` statements.

 This will generate a `RETURNING` clause that
 will always includes all "remote" fields for the `Model`
 provided, will always include the primary key of the
 model (if the model has one), and will include all
 fields marked as "dirty" across all models being inserted
 or updated.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table for the insert or update operation.
  * `models`: Array<[Model](https://github.com/th317erd/mythix-orm/wiki/Model)> | [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       An array of model instances, or a single model instance. These are the models
            that are being inserted or updated.
  * `options`: `object`

       Options for the operation.
  * `context`: `object`

       The same `context` that is provided to [SQLQueryGeneratorBase.generateInsertStatementTail](./SQLQueryGeneratorBase#user-content-method-generateInsertStatementTail) or
            [SQLQueryGeneratorBase.generateUpdateStatementTail](./SQLQueryGeneratorBase#user-content-method-generateUpdateStatementTail), depending on if this is an
            insert or update operation.

 **Return value**: `string`

   Return a `RETURNING` clause to apply to the end of an `UPDATE`
   or `INSERT` statement. If no fields are found for this clause,
   then an empty string will be returned.

 **See also**: [SQLQueryGeneratorBase.generateInsertStatementTail](./SQLQueryGeneratorBase#user-content-method-generateInsertStatementTail), [SQLQueryGeneratorBase.generateUpdateStatementTail](./SQLQueryGeneratorBase#user-content-method-generateUpdateStatementTail), [SQLQueryGeneratorBase._collectRemoteReturningFields](./SQLQueryGeneratorBase#user-content-method-_collectRemoteReturningFields)



<br>

### **<a id="method-generateSelectJoinOnTableQueryCondition"></a>method `SQLQueryGeneratorBase::generateSelectJoinOnTableQueryCondition`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`leftQueryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`rightQueryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`leftField`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`rightField`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`operator`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1056)
Given a table-join query operation, such as `User.where.id.EQ(Role.where.userID)`,
 generate the table-join statement.

 Continuing with the example provided, this would generate the following SQL,
 `"users"."id" = "roles"."userID"`.

 **Arguments**:
  * `leftQueryPart`: `object`

       The "operation frame" or "operation context" for the left-side of the statement.
            In this example this would be the `EQ` "operation context" of `User.where.id.EQ`.
  * `rightQueryPart`: `object`

       The "operation frame" or "operation context" for the right-side of the statement.
            In this example this would be the `userID` "operation context" of `Role.where.userID`.
  * `leftField`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The left-hand side field for the condition. In this example this would be `User.fields.id`.
  * `rightField`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The right-hand side field for the condition. In this example this would be `Role.fields.userID`.
  * `operator`: `string`

       The [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) operator to join the
            table columns on... i.e. `EQ`. This will be passed through [SQLQueryGeneratorBase.generateSelectQueryOperatorFromQueryEngineOperator](./SQLQueryGeneratorBase#user-content-method-generateSelectQueryOperatorFromQueryEngineOperator)
            to get the related SQL operator for the condition.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   Return the table-join condition, i.e. `"users"."id" = "roles"."userID"`.


<br>

### **<a id="method-generateSelectOrderLimitOffset"></a>method `SQLQueryGeneratorBase::generateSelectOrderLimitOffset`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1611)
Generate the `ORDER`, `LIMIT`, and `OFFSET` clauses
 to apply to the query. If any one of these clauses is
 blank, then it will be skipped. If there is no order,
 limit, or offset applied to the query, then an empty
 string will be returned.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the "order by", "limit", and "offset" clauses from.
  * `options`?: `object`

       Options for the operation. These options are simply passed through to the
            the respective calls that generate the sub-parts of this operation.

 **Return value**: `string`

   A combo `ORDER BY ... LIMIT ... OFFSET ...` clause to apply to the query.
   If any one of these sub-parts is empty or invalid, they will be skipped.
   i.e. if there is no `LIMIT` applied to the query, then the `LIMIT` and `OFFSET`
   will be skipped. If there is no output because all sub-parts (clauses) were skipped,
   then an empty string will be returned instead.


<br>

### **<a id="method-generateSelectQueryCondition"></a>method `SQLQueryGeneratorBase::generateSelectQueryCondition`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L922)
Generate a SQL "conditional operator" for a `WHERE` clause.

 Even though this is generally used for `SELECT` statements, it
 may also be used for `UPDATE WHERE ...`, or `DELETE WHERE ...`
 statements as well.

 This method should return a fully formatted "conditional" statement
 for the query's `WHERE` clause.

 **Arguments**:
  * `queryPart`: `object`

       The "operation frame" or "operation context" of the conditional
            operation as found on the `QueryEngine` being used to generate the
            query.
  * `value`: `any`

       The value (right-hand-side) of the conditional operator being generated.
  * `options`?: `object`

       Options for the current database operation.

 **Return value**: `string`

   A fully formatted SQL conditional statement. This may be an `EXISTS`,
   an `ANY` or `ALL`, an `IN`, or some other valid condition for the query.
   i.e. `"users"."id" = 1`.


<br>

### **<a id="method-generateSelectQueryFieldProjection"></a>method `SQLQueryGeneratorBase::generateSelectQueryFieldProjection`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`projectedFields`?: `Map<string, string>`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L722)
Generate a field projection for a `SELECT` statement.
 If a `DISTINCT` operation is in-use, then this will always
 prefix any and all fields projected.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to use to generate the field projection from.
  * `options`?: `object`

       Options that are passed through the operation. These options are
            simply passed to all other sub-methods used in this operation, including
            when stringifying literals.
  * `projectedFields`?: `Map<string, string>`

       Provide the projected fields if they are already known, instead of compiling them
            again via a call to [SQLQueryGeneratorBase.getProjectedFields](./SQLQueryGeneratorBase#user-content-method-getProjectedFields).

 **Return value**: `string`

   Return a comma-separated list of projected fields. If any `DISTINCT`
   clause is set on the `queryEngine`, then that will always come first
   in the list of projected fields.


<br>

### **<a id="method-generateSelectQueryJoinTables"></a>method `SQLQueryGeneratorBase::generateSelectQueryJoinTables`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1205)
Generate the SQL syntax needed to join all tables in the operation.

 For example, this might generate the following SQL
 `INNER JOIN "roles" ON "users"."id" = "roles"."userID" RIGHT JOIN "organizations" ON "organization"."id" = "roles"."organizationID"`.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull table-join operations from.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   A complete join of all tables in the operation that are being joined, including
   the conditions used to join each table.

 **See also**: [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#user-content-method-getJoinTableInfoFromQueryContexts)



<br>

### **<a id="method-generateSelectQueryOperatorFromQueryEngineOperator"></a>method `SQLQueryGeneratorBase::generateSelectQueryOperatorFromQueryEngineOperator`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`operator`: `string` | `Literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`valueIsReference`: `boolean`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L773)
Convert a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) conditional
 operator into the equivalent SQL conditional operator. For example, `EQ` will be converted
 to `=` for most values, `IS` (in the case of `null`, `true`, and `false`), or an `IN` operator
 if an array of values is provided.

 If a literal is provided, then it will be converted to a string using the literal's `toString`
 method and returned.

 Standard conversion table for most SQL connections (results might differ based on the SQL
 connection being used):
 | `QueryEngine` Operator | `Array<any>` | `null` | `true` | `false` | Table Join | Other |
 | -------------------- | ------------ | ------ | ------ | ------- | ---------- | ----- |
 | `EQ` | `IN` | `IS NULL` | `IS TRUE` | `IS FALSE` | `=` | `=` |
 | `NEQ` | `NOT IN` | `IS NOT NULL` | `IS NOT TRUE` | `IS NOT FALSE` | `!=` | `!=` |
 | `GT` | `throw TypeError` | `>` | `>` | `>` | `>` | `>` |
 | `GTE` | `throw TypeError` | `>=` | `>=` | `>=` | `>=` | `>=` |
 | `LT` | `throw TypeError` | `<` | `<` | `<` | `<` | `<` |
 | `LTE` | `throw TypeError` | `<=` | `<=` | `<=` | `<=` | `<=` |
 | `LIKE` | `throw TypeError` | `throw TypeError` | `throw TypeError` | `throw TypeError` | `throw TypeError` | `LIKE` |
 | `NOT_LIKE` | `throw TypeError` | `throw TypeError` | `throw TypeError` | `throw TypeError` | `throw TypeError` | `NOT LIKE` |

 **Arguments**:
  * `queryPart`: `object`

       The `QueryEngine` "operation frame" for this conditional operation.
  * `operator`: `string` | `Literal`

       The `QueryEngine` operator to convert to SQL syntax. If a literal is provided,
            then it will simply be stringified and returned (as the literal operator the user
            specified... whatever that might be).
  * `value`: `any`

       The right-hand-side value for this conditional operator.
  * `valueIsReference`: `boolean`

       If `true`, then this operator is being converted for a table-join operation. If this is
            the case, then `value` will be the "operation context" for the right-side of the table-join.
  * `options`?: `object`

       Options for the operation. This is only used by this method for converting provided literals to strings.

 **Return value**: `string`

   Return SQL syntax for this context-specific conditional operator.


<br>

### **<a id="method-generateSelectStatement"></a>method `SQLQueryGeneratorBase::generateSelectStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1728)
Generate a full `SELECT` statement using the provided
 `queryEngine`.

 This will generate a `SELECT` statement for the underlying
 database that will include the field projection, table joins,
 any `GROUP BY` clause that is applied, all the `WHERE` conditions,
 any sub-queries involved, and an `ORDER BY`, `LIMIT`, and `OFFSET`
 if those are in-use in the query. This method will be recursively
 called for any sub-queries encountered.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to use to generate the `SELECT` statement.
  * `options`?: `object`

       Options for the operation. These options are passed through all generation calls
            invoked inside this method, and so impact all methods used to generate the statement,
            including methods used for column escaping, literal conversion, etc...
            Though these options are often connection-specific,
            the following options are available across all connections:
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `includeRelations` | `boolean` | `false` | If `true`, then a `.PROJECT('*')` will be applied for you, including all tables used in the operation in the output. |
       | `isSubQuery` | `boolean` | `false` | Though often not used directly by the user, if this option is `true`, then it will alter how the `SELECT` statement is generated... for example, the `ORDER BY` clause might be skipped entirely, or the field projection might be altered. |
       | `returnFieldProjection` | `boolean` | `false` | If `true`, then return an object with the shape `{ sql, projectionFields }`, where `sql` is the `SELECT` statement, and `projectionFields` are the fields that were projected. |

 **Return value**: `string`

   A fully generated `SELECT` statement that can be used directly in the underlying database
   to query data.


<br>

### **<a id="method-generateSelectWhereConditions"></a>method `SQLQueryGeneratorBase::generateSelectWhereConditions`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1282)
Generate all `WHERE` conditions using the provided
 [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine).

 This will take all conditional operations defined by the query engine,
 and generate a full `WHERE` condition, `AND`ing or `OR`ing all conditions
 together, including grouping and sub-grouping conditions where needed.

 **Notes**:
   * This method can be recursively called if a sub-query is encountered that
   also has `WHERE` conditions.
   * Even though this method's name implies generating `WHERE` conditions for a `SELECT`
   statement, it is also used for non-SELECT statements, such as `UPDATE WHERE ...`,
   and `DELETE WHERE ...`.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull conditions from.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   All SQL conditional operators for a `WHERE` statement, not including the
   `WHERE` prefix. i.e. `"users"."id" = 1 OR "users"."firstName" = 'Bob'`. An
   empty string will be returned if there are no conditional operators used in
   the provided query engine.


<br>

### **<a id="method-generateSQLJoinTypeFromQueryEngineJoinType"></a>method `SQLQueryGeneratorBase::generateSQLJoinTypeFromQueryEngineJoinType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinType`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`outer`: `boolean`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1127)
Take a join type from a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)
 instance, and convert it to the proper join type for the underlying database.

 **Arguments**:
  * `joinType`: `string`

       The join type, as specified by the [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine). This
            will generally be one of `'inner'`, `'left'`, `'right'`, `'full'`, or `'cross'`, but
            it might also be a user-defined table join type (in which case is is expected to already
            be in the correct format for the underlying database).
  * `outer`: `boolean`

       If `true`, then this is an "outer join", instead of an "inner join". i.e. a `'left'` join
            type would be converted to a `LEFT OUTER JOIN` instead of a `LEFT INNER JOIN`.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   The SQL join type, used to join tables. i.e. `LEFT JOIN`.


<br>

### **<a id="method-generateTruncateTableStatement"></a>method `SQLQueryGeneratorBase::generateTruncateTableStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3049)
Generate a `TRUNCATE TABLE` statement.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that defines the table being truncated.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   Return a fully formatted `TRUNCATE TABLE` statement.


<br>

### **<a id="method-generateUpdateStatement"></a>method `SQLQueryGeneratorBase::generateUpdateStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`model`: `object` | [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: `null` | [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2697)
Generate an `UPDATE` statement.

 Update statements in Mythix ORM generally take one of
 two forms: 1) Update a single model instance, or 2) Update
 one or more columns across multiple rows at once.

 When updating a single model instance, the provided `model`
 argument should the model instance to update, and is expected
 to have dirty fields. If on the other hand the `queryEngine`
 argument is provided, and is a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) instance,
 then the provided `model` argument should be a raw object
 of attributes (field names) to update across all matching rows.

 **Arguments**:
  * `model`: `object` | [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model instance being updated. Bulk-updates aren't really supported
            well by any SQL database, so Mythix ORM takes the long route and
            updates model instances one-by-one. If `queryEngine` is a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) instance,
            then this should be a raw object listing the attributes (field names and values)
            that should be applied across all matching rows.
  * `queryEngine`: `null` | [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine used for the update statement--if any. Updates have
            two primary paths: 1) update a single model instance, or 2) update across
            multiple rows at once. For the latter, a query engine will be used to
            select which rows to update. In this case, the `queryEngine` argument
            here will be a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) instance.
            In the case that we are updating a single model instance, then this
            `queryEngine` will be `null`.
  * `options`: `object`

       Options for the operation.

 **Return value**: `string`

   Return a fully formatted `UPDATE` statement, either for
   updating a single model instance, or for updating multiple
   rows at once using the provided attributes.


<br>

### **<a id="method-generateUpdateStatementTail"></a>method `SQLQueryGeneratorBase::generateUpdateStatementTail`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`model`: `object` | [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: `QueryEngine` | `null;`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`escapedTableName`: `string;`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`modelChanges`: `Array<object>;`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`dirtyFields`: `Array<Field>;`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`where`: `string` | `null;`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L2657)
Generate a "tail" for an `UPDATE` statement.

 This method is provided to allow the connection
 itself for any given database to "tack on extra" to
 an `UPDATE` statement. This is commonly used by databases
 to add on a `RETURNING` clause to the `UPDATE` statement.
 However, its primary purpose is just to allow the engine
 (or the user via overloading) to add on any "extra" to
 an `UPDATE` statement.

 **Arguments**:
  * `model`: `object` | [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model instance being updated. Bulk-updates aren't really supported
            well by any SQL database, so Mythix ORM takes the long route and
            updates model instances one-by-one. If `queryEngine` is a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine) instance,
            then this should be a raw object listing the attributes (field names and values)
            that should be applied across all matching rows.
  * `queryEngine`: `QueryEngine` | `null;`
  * `options`: `object`

       Options for the operation.
  * `context`: `object`

       Useful information about the update operation taking place. This is an
            object with the shape:
            ```javascript
            {
  * `escapedTableName`: `string;`
  * `modelChanges`: `Array<object>;`
  * `dirtyFields`: `Array<Field>;`
  * `where`: `string` | `null;`

       }
            ```

 **Return value**: `string`

   Any "extra" SQL to add onto the end of the `UPDATE` statement.
   Most connection drivers will usually use this for a `RETURNING` clause.


<br>

### **<a id="method-generateWhereAndOrderLimitOffset"></a>method `SQLQueryGeneratorBase::generateWhereAndOrderLimitOffset`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1682)
Generate the `WHERE`, `ORDER`, `LIMIT`, and `OFFSET` clauses
 to apply to the query. If any one of these clauses is
 blank, then it will be skipped. If there is no output because
 all clauses were skipped, then an empty string will be returned instead.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the conditions, "order by", "limit", and "offset" clauses from.
  * `options`?: `object`

       Options for the operation. These options are simply passed through to the
            the respective calls that generate the sub-parts of this operation. One
            common option that can be used here for all connections is the `separateWhereAndOrder`
            option. If `true`, then an object with the following shape will be returned:
            `{ where: string; orderLimitOffset: string; }`, splitting the clauses apart and
            returning them separately.

 **Return value**: `string`

   A combo `WHERE ... ORDER BY ... LIMIT ... OFFSET ...` clause to apply to the query.
   If any one of these sub-parts is empty or invalid, they will be skipped.
   i.e. if there is no `LIMIT` applied to the query, then the `LIMIT` and `OFFSET`
   will be skipped. If there are no conditions for the query, then the `WHERE` clause
   will be skipped. If there is no output because all sub-parts (clauses) were skipped,
   then an empty string will be returned instead.


<br>

### **<a id="method-getEscapedColumnName"></a>method `SQLQueryGeneratorBase::getEscapedColumnName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L92)
Get the escaped column name for the field provided.

 Given a field, return the full column name (including the table)
 of that field, escaped for the underlying databases.
 For example, given the field `User.fields.id`, return `"users"."id"`--assuming
 the underlying database uses double quotes for escaping identifiers.

 This method will use the `columnName` defined on the field for the name
 of the column, if defined, or will use `fieldName` as defined on the field
 as the column name if no `columnName` is defined. To get the name of the table,
 this method will use [getTableName](https://github.com/th317erd/mythix-orm/wiki/Model#method-static-getTableName)
 on the model that owns the `field` provided.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that owns the `field` provided.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to operate on.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `columnNameOnly` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the name of the table. |
       | `columnNamePrefix` | `string` | `''` | Prefix the column name with this value before escaping it. |
       | `tableNamePrefix` | `string` | `''` | Only applicable if `columnNameOnly` is `false`. Used to prefix the table name before escaping it. |

 **Return value**: `string`

   The fully escaped column name, including the table the column exists on. i.e. `"users"."id"`.


<br>

### **<a id="method-getEscapedFieldName"></a>method `SQLQueryGeneratorBase::getEscapedFieldName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L50)
Escape a field name, usually for a projection alias.
 This method is primarily used for generating aliases
 for projected fields.

 This method will take the field it is given, and turn
 it into a fully qualified field name, escaped as an identifier
 for the underlying database.

 For example, given the field `User.fields.id`, this method will return
 `"User:id"`--assuming that double quotes are used in the underlying
 database to escape an identifier.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that owns the `field` provided.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to operate on.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `fieldNameOnly` | `boolean` | `false` | If `true`, then only use the `fieldName` of the field, ignoring the model name in the operation (resulting in a non-fully-qualified field name) |

 **Return value**: `string`

   The field's name, escaped for the underlying database. i.e. `"User:id"`.


<br>

### **<a id="method-getEscapedModelFields"></a>method `SQLQueryGeneratorBase::getEscapedModelFields`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `object`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L206)
Pass all non-virtual model fields through
 [SQLQueryGeneratorBase.getEscapedFieldName](./SQLQueryGeneratorBase#user-content-method-getEscapedFieldName),
 [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#user-content-method-getEscapedColumnName),
 or [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#user-content-method-getEscapedProjectionName).

 This method is used to bulk-escape all model fields, using one
 of the methods listed above. If the `asProjection` `options` is
 used, then all fields will be escaped using [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#user-content-method-getEscapedProjectionName).
 If the `asColumn` `options` is used, then escape all fields using
 [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#user-content-method-getEscapedColumnName). Otherwise,
 if no `options` are specified, then escape all model fields using
 [SQLQueryGeneratorBase.getEscapedFieldName](./SQLQueryGeneratorBase#user-content-method-getEscapedFieldName) instead.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model whose fields are to be escaped. Only non-virtual fields are operated upon.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `asProjection` | `boolean` | `false` | If `true`, then use [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#user-content-method-getEscapedProjectionName) to escape the model's fields. |
       | `asColumn` | `boolean` | `false` | If `true`, then use [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#user-content-method-getEscapedColumnName) to escape the model's fields. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the alias for the projection. |
       | `columnNameOnly` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the name of the table. |
       | `columnNamePrefix` | `string` | `''` | Prefix the column name with this value before escaping it. |
       | `tableNamePrefix` | `string` | `''` | Only applicable if `columnNameOnly` is `false`. Used to prefix the table name before escaping it. |

 **Return value**: `object`

   Return an object that maps all escaped model fields. Each key will be the fully qualified name of the field,
   each value will be the escaped field as a string.


<br>

### **<a id="method-getEscapedProjectionName"></a>method `SQLQueryGeneratorBase::getEscapedProjectionName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L168)
Given a field, escape it for the projection,
 optionally including an alias for the field.

 For example, given the field `User.fields.id`, return
 the projected field with an alias: `"users"."id" AS "User:id"`.
 By default, this will use [SQLQueryGeneratorBase.getEscapedFieldName](./SQLQueryGeneratorBase#user-content-method-getEscapedFieldName)
 for the alias, unless the `as` `options` is provided. If `as`
 is provided to the `options`, then use that as the literal field
 alias instead.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that owns the `field` provided.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to operate on.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the alias for the projection. |
       | `columnNameOnly` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the name of the table. |
       | `columnNamePrefix` | `string` | `''` | Prefix the column name with this value before escaping it. |
       | `tableNamePrefix` | `string` | `''` | Only applicable if `columnNameOnly` is `false`. Used to prefix the table name before escaping it. |
       | `as` | `string` | `undefined` | If set to a valid string, then this will be used for the `AS` alias of the column instead of the default. |

 **Return value**: `string`

   The fully escaped column name, for use in the projection. i.e. `"users"."id" AS "User:id"`.


<br>

### **<a id="method-getEscapedTableName"></a>method `SQLQueryGeneratorBase::getEscapedTableName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`modelOrField`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model) | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L130)
Get the escaped table name for the model or field provided.

 Give a model or field, access the model to get the table name
 for the model, and escape it for the underlying database.
 If given a field, then the parent model for that field will be
 retrieved via `field.Model`. Once a model is ascertained, then
 call [getTableName](https://github.com/th317erd/mythix-orm/wiki/Model#method-static-getTableName)
 on the model to get the table name in the underlying database for this
 model, escaping it before it is returned.

 **Arguments**:
  * `modelOrField`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model) | [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       A model class, or a field to fetch the model class from.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `tableNamePrefix` | `string` | `''` | Used to prefix the table name before escaping it. |

 **Return value**: `string`

   The table name for the given model, escaped for the underlying database. i.e. `"users"`.


<br>

### **<a id="method-getFieldDefaultValue"></a>method `SQLQueryGeneratorBase::getFieldDefaultValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`fieldName`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `undefined` | `string` | `Literal`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1813)
Get the default value for a field.

 This method is used for `CREATE TABLE`, `ALTER TABLE`, `UPDATE`, and `INSERT`
 statements. It uses the `defaultValue` of the `field` provided
 to fetch any `DEFAULT` that might be applicable to the field
 at the database level for a `CREATE TABLE` or `ALTER TABLE` statement. It might
 also be used for things like `created_at` and `updated_at` fields during `UPDATE`
 or `INSERT` statements.

 Most default values for fields are applied client-side by Mythix ORM
 immediately before an `INSERT` or `UPDATE` statement is executed.
 However, some of them are set directly at the database level for field
 defaults, such as `AUTOINCREMENT`, and some date and times types (i.e. `NOW`).
 This method will return a string representing the default value that
 should be applied to a column (i.e. `DEFAULT NOW()`), or it will return
 a literal defining the default value that might change the entire statement.
 For example, `AUTOINCREMENT` in PostgreSQL is actually handled by converting
 the data type of the field to a `SERIAL` type.

 This method is also used to fetch the default value for columns during an
 `UPDATE` or `INSERT` statement. For example, for `created_at` and `updated_at`
 fields, the default might be set during `INSERT` or always set on `UPDATE` operations.

 **Arguments**:
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to fetch the `defaultValue` from, if any.
  * `fieldName`: `string`

       The name of the field the default value is being fetched for. This should always be
            the same as `field.fieldName`.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `escape` | `boolean` | `true` | If `true`, then Mythix ORM will escape the default value found (i.e. with single quotes) so it is treated as a "value" in the underlying database. |
       | `isInsertOperation` | `boolean` | `false` | If `true`, then Mythix ORM is reporting that this is for an `INSERT` operation. |
       | `isUpdateOperation` | `boolean` | `false` | If `true`, then Mythix ORM is reporting that this is for an `UPDATE` operation. |
       | `rawLiterals` | `boolean` | `false` | If `true`, then Mythix ORM will return the literal raw without stringifying it--if the default value is a literal. |
       | `remoteOnly` | `boolean` | `false` | If `true`, then Mythix ORM will only return a default for the field if it is flagged as a "remote" or "literal" default value (i.e. an `AUTOINCREMENT` default would be flagged "remote"). |
       | `useDefaultKeyword` | `boolean` | `true` | If `true`, then Mythix ORM will prefix any default value found with a `DEFAULT` statement (for use in `CREATE TABLE` statements). |

 **Return value**: `undefined` | `string` | `Literal`

   Return a string representing the escaped default value, a Literal if the `rawLiterals` option is `true`,
   or `undefined` if the field has no default value. A default value will not always be returned from this
   method simply because the provided `field` has a `defaultValue` property. Only default values applicable
   at the database level, or applicable to the operation being carried out will be returned.


<br>

### **<a id="method-getJoinTableInfoFromQueryContexts"></a>method `SQLQueryGeneratorBase::getJoinTableInfoFromQueryContexts`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`leftQueryContext`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`rightQueryContext`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinType`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `TableJoinInformation`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L372)
Given two "operation contexts" from a [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)
 instance, collection the information required to join two tables.

 Using the "left side" context of the operation being calculated, find the "root model"
 of the query, and compile table-join information with the "right side" context of
 the operation, joining the "root model" on the left-side with the model and field specified on
 the right-side of the operation.

 A table-join looks like `User.where.id.EQ(Role.where.userID)`. In this context, the `User.where.id`
 would be the "left side", and `Role.where.userID` would be the "right side".

 **Interface**:
  * ```typescript
    interface TableJoinInformation {
      operator: string; // The operator used for the table-join, i.e. "EQ"
      joinType: string; // The database specific join-type for the table-join, i.e. "INNER JOIN"
      rootModelName: string; // The name of the "root model" for the query
      joinModel: class Model; // The the model being joined to the "root model"
      joinModelName: string; // The name of the model being joined to the "root model"
      leftSideModel: class Model; // The model on the left-side of the table-join
      leftSideModelName: string; // The name of the model on the left-side of the table-join
      leftQueryContext: object; // The "operation context" of the left-side of the operation
      leftSideField: Field; // The field on the left side of the table-join
      rightSideModel: class Model; // The model on the right-side of the table-join
      rightSideModelName: string; // The model name of the model on the right-side of the table-join
      rightQueryContext: object; // The "operation context" of the right-side of the operation
      rightSideField: Field; // The field on the right-side of the table-join
    }
    ```

 **Arguments**:
  * `leftQueryContext`: `object`

       The left-side "operation context" of the query engine to compile the "root model" information
            from.
  * `rightQueryContext`: `object`

       The right-side "operation context" of the query engine to compile the "join model" information
            from.
  * `joinType`: `string`

       The join-type (LEFT, RIGHT, INNER, CROSS, etc...) for the join-table operation.
  * `options`?: `object`

       The options for the operation. These aren't used by default by Mythix ORM, and instead are
            provided for the user if the user should overload this method. These will be the options for
            the operation taking place (i.e. a `SELECT` operation).

 **Return value**: `TableJoinInformation`

   Return an object containing all information needed to generate a table-join query.


<br>

### **<a id="method-getProjectedFields"></a>method `SQLQueryGeneratorBase::getProjectedFields`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`asMap`: `boolean`,<br>): `Map<string, string>` | `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L282)
Get the field projection for the operation taking place.

 This will prepare all fields in the projection, along with
 any literals, and will also merge any `ORDER BY` clause fields
 into the projection. The result will be either a `Map`, containing
 all projected fields and literals, or will be an `Array` of just
 the projected fields, escaped and prepared for the underlying database.
 A `Map` of the fields will be returned instead of an array if the `asMap`
 argument is set to `true`.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to fetch the field projection (and order) from.
  * `options`?: `object`

       Options for the operation. These options aren't used directly by this method,
            but instead are passed off to the sub-methods that are called to complete the
            operation, such as the `toString` method for literals, the [SQLQueryGeneratorBase.getQueryEngineOrder](./SQLQueryGeneratorBase#user-content-method-getQueryEngineOrder)
            to get the field ordering, and to the [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#user-content-method-getEscapedProjectionName) to
            project the fields.
  * `asMap`: `boolean`

       If `true`, then return a `Map` of the projected fields, instead of an `Array`. This
            is used for example internally by `SELECT` operations to know which fields were
            projected. Each key in this `Map` is a fully qualified field name (to link the projection
            back to its field), or a fully expanded literal string for literals. The value for each
            property in this map in the projected field or literal value itself, as a string.

 **Return value**: `Map<string, string>` | `Array<string>`

   A `Map` of the projected fields if the `asMap` argument is `true`, or an `Array` of the
   projected fields otherwise.


<br>

### **<a id="method-getQueryEngineOrder"></a>method `SQLQueryGeneratorBase::getQueryEngineOrder`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Map<string, { value: Field | Literal | string; direction?: '+' | '-'; ... }>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L245)
Get the `ORDER` clause from the provided [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine).
 If none is found, then call [Connection.getDefaultOrder](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-getDefaultOrder)
 to get the default order for the operation.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to fetch the `ORDER` clause from.
  * `options`?: `object`

       The options object provided to the operation that is taking place. This isn't used
            by this method, but instead is passed off to [Connection.getDefaultOrder](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-getDefaultOrder)
            in case the connection (or user) needs the options to produce a default ordering.

 **Return value**: `Map<string, { value: Field | Literal | string; direction?: '+' | '-'; ... }>`

   Return the field-set for the default ordering to apply to the operation taking place.
   This `Map` should have the same format as is returned by [ModelScope.mergeFields](https://github.com/th317erd/mythix-orm/wiki/ModelScope#method-mergeFields).


<br>

### **<a id="method-prepareArrayValuesForSQL"></a>method `SQLQueryGeneratorBase::prepareArrayValuesForSQL`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`array`,<br>)** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L699)
A convenience method that proxies to [SQLConnectionBase.prepareArrayValuesForSQL](./SQLConnectionBase#user-content-method-prepareArrayValuesForSQL).

 **Arguments**:
  * `array`

 **See also**: [SQLConnectionBase.prepareArrayValuesForSQL](./SQLConnectionBase#user-content-method-prepareArrayValuesForSQL)



<br>

### **<a id="method-sortJoinRelationOrder"></a>method `SQLQueryGeneratorBase::sortJoinRelationOrder`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`joins`: `Map<string, Array<TableJoinInformation>>`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1168)
Sort the table joins into a predictable order.

 Since table-join operations can exist anywhere in a query,
 this will take all table-join operations for the query, and
 sort them so that they are in a predictable order.
 By default the order will be in "dependency order", so if for
 example there is a join against the `Role` table, and the `Role`
 table "depends on" the `User` table, then the `Role` table will
 come first in the list of table joins.

 Why sort the table joins at all? Mythix ORM always does its best to
 keep all queries consistent, if for no other reason than for caching
 purposes (so the query itself can be used as a cache key).

 **Arguments**:
  * `joins`: `Map<string, Array<TableJoinInformation>>`

       A map of all table-joins taking place. Each key in this map is the name
            of a model being joined. Each value is an array of `TableJoinInformation`
            that defines how two tables will be joined to each other. This array is
            what is sorted with this operation.

 **Return value**: `Array<string>`

   An array of model names, sorted in order, used as "ordered keys"
   into the provided `Map` to generate the table-joins for the query.

 **See also**: [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#user-content-method-getJoinTableInfoFromQueryContexts)



<br>

### **<a id="method-toConnectionString"></a>method `SQLQueryGeneratorBase::toConnectionString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L3429)
Convert the provided `queryEngine` into
 a `SELECT` statement.

 This is similar to a `toSQL` method in other ORMs.
 It is usually called directly from the `queryEngine` itself,
 i.e. `queryEngine.toString()` will call this method.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to use to generate a `SELECT` statement.
  * `options`?: `object`

       Options for the operation. These are simply passed off to [SQLQueryGeneratorBase.generateSelectStatement](./SQLQueryGeneratorBase#user-content-method-generateSelectStatement).

 **Return value**: `string`

   A fully formatted `SELECT` statement, that was generated from
   the provided `queryEngine`.


<br>



<br>



