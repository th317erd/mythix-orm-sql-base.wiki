# class `SQLQueryGeneratorBase` extends `QueryGeneratorBase` [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L18)

The "base" SQL generator for all SQL-type databases.


### **<a name="method-_averageLiteralToString"></a>method `SQLQueryGeneratorBase::_averageLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [AverageLiteral](https://github.com/th317erd/mythix-orm/wiki/AverageLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L468)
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

### **<a name="method-_countLiteralToString"></a>method `SQLQueryGeneratorBase::_countLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [CountLiteral](https://github.com/th317erd/mythix-orm/wiki/CountLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L500)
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

### **<a name="method-_distinctLiteralToString"></a>method `SQLQueryGeneratorBase::_distinctLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [DistinctLiteral](https://github.com/th317erd/mythix-orm/wiki/DistinctLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L536)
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

### **<a name="method-_fieldLiteralToString"></a>method `SQLQueryGeneratorBase::_fieldLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [FieldLiteral](https://github.com/th317erd/mythix-orm/wiki/FieldLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L582)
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

### **<a name="method-_getLiteralAlias"></a>method `SQLQueryGeneratorBase::_getLiteralAlias`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: inherits from [LiteralBase](https://github.com/th317erd/mythix-orm/wiki/LiteralBase),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L437)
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

### **<a name="method-_maxLiteralToString"></a>method `SQLQueryGeneratorBase::_maxLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [MaxLiteral](https://github.com/th317erd/mythix-orm/wiki/MaxLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L611)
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

### **<a name="method-_minLiteralToString"></a>method `SQLQueryGeneratorBase::_minLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [MinLiteral](https://github.com/th317erd/mythix-orm/wiki/MinLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L643)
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

### **<a name="method-_sumLiteralToString"></a>method `SQLQueryGeneratorBase::_sumLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [SumLiteral](https://github.com/th317erd/mythix-orm/wiki/SumLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L675)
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

### **<a name="method-formatLikeValue"></a>method `SQLQueryGeneratorBase::formatLikeValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `QueryConditionContext`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L859)
Format a `LIKE` or `NOT LIKE` value.

 Mythix ORM requires that '%' and `_` characters be used for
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

### **<a name="method-generateConditionPostfix"></a>method `SQLQueryGeneratorBase::generateConditionPostfix`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `QueryConditionContext`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L889)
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

### **<a name="method-generateFromTableOrTableJoin"></a>method `SQLQueryGeneratorBase::generateFromTableOrTableJoin`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinType`: `string` | `null`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1012)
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

       Options to provide to [SQLQueryGeneratorBase.getEscapedTableName](./SQLQueryGeneratorBase#method-getEscapedTableName) for the operation.

 **Return value**: `string`

   A `FROM "table_name"` statement, or a table join statement, such as
   `INNER JOIN "table_name"`.


<br>

### **<a name="method-generateGroupByAndHavingClause"></a>method `SQLQueryGeneratorBase::generateGroupByAndHavingClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1529)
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
            [SQLQueryGeneratorBase.generateGroupByClause](./SQLQueryGeneratorBase#method-generateGroupByClause) and [SQLQueryGeneratorBase.generateHavingClause](./SQLQueryGeneratorBase#method-generateHavingClause)
            internal calls this method makes.

 **Return value**: `string`

   A full `GROUP BY` clause, including any `HAVING` clause specified. An empty string
   will be returned if there is no `GROUP_BY` operation specified on the `queryEngine`
   provided.

 **See also**: [SQLQueryGeneratorBase.generateGroupByClause](./SQLQueryGeneratorBase#method-generateGroupByClause), [SQLQueryGeneratorBase.generateHavingClause](./SQLQueryGeneratorBase#method-generateHavingClause)



<br>

### **<a name="method-generateGroupByClause"></a>method `SQLQueryGeneratorBase::generateGroupByClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string` | `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1448)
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

### **<a name="method-generateHavingClause"></a>method `SQLQueryGeneratorBase::generateHavingClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1501)
Generate a `HAVING` clause to be used in combination with a
 `GROUP BY` clause.

 This simple calls [SQLQueryGeneratorBase.generateSelectWhereConditions](./SQLQueryGeneratorBase#method-generateSelectWhereConditions)
 on the provided `queryEngine`, and if there is a result, wraps the conditions generated
 inside a `HAVING (...)` clause. If no conditions are generated, then an empty string will
 be returned instead.

 **Arguments**:
  * `queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine)

       The query engine to pull the "group by" conditions from.
  * `options`?: `object`

       Options for the operation. These options are simply passed through to the
            [SQLQueryGeneratorBase.generateSelectWhereConditions](./SQLQueryGeneratorBase#method-generateSelectWhereConditions) call.

 **Return value**: `string`

   A `HAVING (...)` clause if conditions were found on the provided `queryEngine`, or
   an empty string if no conditions were found.

 **See also**: [SQLQueryGeneratorBase.generateSelectWhereConditions](./SQLQueryGeneratorBase#method-generateSelectWhereConditions)



<br>

### **<a name="method-generateJoinOnTableQueryConditions"></a>method `SQLQueryGeneratorBase::generateJoinOnTableQueryConditions`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinInfos`: `Array<TableJoinInformation>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1081)
Take the join table information from a call to
 [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#method-getJoinTableInfoFromQueryContexts)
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

 **See also**: [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#method-getJoinTableInfoFromQueryContexts)



<br>

### **<a name="method-generateLimitClause"></a>method `SQLQueryGeneratorBase::generateLimitClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`limit`: `number` | `Literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1561)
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

### **<a name="method-generateOffsetClause"></a>method `SQLQueryGeneratorBase::generateOffsetClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`offset`: `number` | `Literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1579)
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

### **<a name="method-generateOrderClause"></a>method `SQLQueryGeneratorBase::generateOrderClause`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string` | `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1371)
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
       | `rawOrder` | `boolean` | `false` | If `true`, then return the order fields (and literals) as a raw Array instead of a comma-separated list of fields. |
       | `onlyProjectedFields` | `boolean` | `true` | If `true`, then only list fields that are also in the projection. |
       | `projectionFields` | `Map<string, object>` | Result of `getProjectedFields` | The fields that have been projected, to be used in combination with the `onlyProjectedFields` option. |
       | `reverseOrder` | `boolean` | `false` | If `true`, then reverse the sort order of all fields. |

 **Return value**: `string` | `Array<string>`

   If the `rawOrder` `options` is `false`, then return a fully completed `ORDER BY` clause,
   listing all the fields and their sort order. If no order has been specified by the query engine
   (or the connection), then return an empty string instead. If the `rawOrder` `options` is `true`,
   then return an array of the ordered fields instead.


<br>

### **<a name="method-generateSelectJoinOnTableQueryCondition"></a>method `SQLQueryGeneratorBase::generateSelectJoinOnTableQueryCondition`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`leftQueryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`rightQueryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`leftField`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`rightField`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`operator`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1050)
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
            table columns on... i.e. `EQ`. This will be passed through [SQLQueryGeneratorBase.generateSelectQueryOperatorFromQueryEngineOperator](./SQLQueryGeneratorBase#method-generateSelectQueryOperatorFromQueryEngineOperator)
            to get the related SQL operator for the condition.
  * `options`?: `object`

       Options for the operation.

 **Return value**: `string`

   Return the table-join condition, i.e. `"users"."id" = "roles"."userID"`.


<br>

### **<a name="method-generateSelectOrderLimitOffset"></a>method `SQLQueryGeneratorBase::generateSelectOrderLimitOffset`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1605)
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

### **<a name="method-generateSelectQueryCondition"></a>method `SQLQueryGeneratorBase::generateSelectQueryCondition`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L916)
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

### **<a name="method-generateSelectQueryFieldProjection"></a>method `SQLQueryGeneratorBase::generateSelectQueryFieldProjection`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`projectedFields`?: `Map<string, string>`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L716)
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
            again via a call to [SQLQueryGeneratorBase.getProjectedFields](./SQLQueryGeneratorBase#method-getProjectedFields).

 **Return value**: `string`

   Return a comma-separated list of projected fields. If any `DISTINCT`
   clause is set on the `queryEngine`, then that will always come first
   in the list of projected fields.


<br>

### **<a name="method-generateSelectQueryJoinTables"></a>method `SQLQueryGeneratorBase::generateSelectQueryJoinTables`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1199)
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

 **See also**: [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#method-getJoinTableInfoFromQueryContexts)



<br>

### **<a name="method-generateSelectQueryOperatorFromQueryEngineOperator"></a>method `SQLQueryGeneratorBase::generateSelectQueryOperatorFromQueryEngineOperator`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryPart`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`operator`: `string` | `Literal`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`valueIsReference`: `boolean`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L767)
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

### **<a name="method-generateSelectStatement"></a>method `SQLQueryGeneratorBase::generateSelectStatement`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1722)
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
       | `returnFieldProjection` | `boolean` | `false` | If `true`, then return an object with the shape `{ sql, projectionFields }`, where `sql` is the `SELECT` statement, and `projectionFields` are the fields that were projected. |
       | `isSubQuery` | `boolean` | `false` | Though often not used directly by the user, if this option is `true`, then it will alter how the `SELECT` statement is generated... for example, the `ORDER BY` clause might be skipped entirely, or the field projection might be altered. |

 **Return value**: `string`

   A fully generated `SELECT` statement that can be used directly in the underlying database
   to query data.


<br>

### **<a name="method-generateSelectWhereConditions"></a>method `SQLQueryGeneratorBase::generateSelectWhereConditions`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1276)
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

### **<a name="method-generateSQLJoinTypeFromQueryEngineJoinType"></a>method `SQLQueryGeneratorBase::generateSQLJoinTypeFromQueryEngineJoinType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinType`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`outer`: `boolean`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1121)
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

### **<a name="method-generateWhereAndOrderLimitOffset"></a>method `SQLQueryGeneratorBase::generateWhereAndOrderLimitOffset`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1676)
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

### **<a name="method-getEscapedColumnName"></a>method `SQLQueryGeneratorBase::getEscapedColumnName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L86)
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

### **<a name="method-getEscapedFieldName"></a>method `SQLQueryGeneratorBase::getEscapedFieldName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L44)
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

### **<a name="method-getEscapedModelFields"></a>method `SQLQueryGeneratorBase::getEscapedModelFields`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `object`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L200)
Pass all non-virtual model fields through
 [SQLQueryGeneratorBase.getEscapedFieldName](./SQLQueryGeneratorBase#method-getEscapedFieldName),
 [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#method-getEscapedColumnName),
 or [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#method-getEscapedProjectionName).

 This method is used to bulk-escape all model fields, using one
 of the methods listed above. If the `asProjection` `options` is
 used, then all fields will be escaped using [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#method-getEscapedProjectionName).
 If the `asColumn` `options` is used, then escape all fields using
 [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#method-getEscapedColumnName). Otherwise,
 if no `options` are specified, then escape all model fields using
 [SQLQueryGeneratorBase.getEscapedFieldName](./SQLQueryGeneratorBase#method-getEscapedFieldName) instead.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model whose fields are to be escaped. Only non-virtual fields are operated upon.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `asProjection` | `boolean` | `false` | If `true`, then use [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#method-getEscapedProjectionName) to escape the model's fields. |
       | `asColumn` | `boolean` | `false` | If `true`, then use [SQLQueryGeneratorBase.getEscapedColumnName](./SQLQueryGeneratorBase#method-getEscapedColumnName) to escape the model's fields. |
       | `noProjectionAliases` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the alias for the projection. |
       | `columnNameOnly` | `boolean` | `false` | If `true`, then escape only the column name, and don't include the name of the table. |
       | `columnNamePrefix` | `string` | `''` | Prefix the column name with this value before escaping it. |
       | `tableNamePrefix` | `string` | `''` | Only applicable if `columnNameOnly` is `false`. Used to prefix the table name before escaping it. |

 **Return value**: `object`

   Return an object that maps all escaped model fields. Each key will be the fully qualified name of the field,
   each value will be the escaped field as a string.


<br>

### **<a name="method-getEscapedProjectionName"></a>method `SQLQueryGeneratorBase::getEscapedProjectionName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L162)
Given a field, escape it for the projection,
 optionally including an alias for the field.

 For example, given the field `User.fields.id`, return
 the projected field with an alias: `"users"."id" AS "User:id"`.
 By default, this will use [SQLQueryGeneratorBase.getEscapedFieldName](./SQLQueryGeneratorBase#method-getEscapedFieldName)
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

### **<a name="method-getEscapedTableName"></a>method `SQLQueryGeneratorBase::getEscapedTableName`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`modelOrField`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model) | [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L124)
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

### **<a name="method-getJoinTableInfoFromQueryContexts"></a>method `SQLQueryGeneratorBase::getJoinTableInfoFromQueryContexts`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`leftQueryContext`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`rightQueryContext`: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`joinType`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `TableJoinInformation`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L366)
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

### **<a name="method-getProjectedFields"></a>method `SQLQueryGeneratorBase::getProjectedFields`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`asMap`: `boolean`,<br>): `Map<string, string>` | `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L276)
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
            operation, such as the `toString` method for literals, the [SQLQueryGeneratorBase.getQueryEngineOrder](./SQLQueryGeneratorBase#method-getQueryEngineOrder)
            to get the field ordering, and to the [SQLQueryGeneratorBase.getEscapedProjectionName](./SQLQueryGeneratorBase#method-getEscapedProjectionName) to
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

### **<a name="method-getQueryEngineOrder"></a>method `SQLQueryGeneratorBase::getQueryEngineOrder`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](https://github.com/th317erd/mythix-orm/wiki/QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Map<string, { value: Field | Literal | string; direction?: '+' | '-'; ... }>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L239)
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
   This `Map` should have the same format as is returned by ModelScope.margeFields.


<br>

### **<a name="method-prepareArrayValuesForSQL"></a>method `SQLQueryGeneratorBase::prepareArrayValuesForSQL`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`array`,<br>)** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L693)
A convenience method that proxies to [SQLConnectionBase.prepareArrayValuesForSQL](./SQLConnectionBase#method-prepareArrayValuesForSQL).

 **Arguments**:
  * `array`

 **See also**: [SQLConnectionBase.prepareArrayValuesForSQL](./SQLConnectionBase#method-prepareArrayValuesForSQL)



<br>

### **<a name="method-sortJoinRelationOrder"></a>method `SQLQueryGeneratorBase::sortJoinRelationOrder`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`joins`: `Map<string, Array<TableJoinInformation>>`,<br>): `Array<string>`** [📜](https://github.com/th317erd/mythix-orm-sql-base/blob/main/lib/sql-query-generator-base.js#L1162)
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

 **See also**: [SQLQueryGeneratorBase.getJoinTableInfoFromQueryContexts](./SQLQueryGeneratorBase#method-getJoinTableInfoFromQueryContexts)



<br>



<br>



