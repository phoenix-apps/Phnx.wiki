<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [CrudRepository\`3](#T-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3')
  - [#ctor(context,accessor)](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-#ctor-`0,System-Func{`0,Microsoft-EntityFrameworkCore-DbSet{`1}}- 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.#ctor(`0,System.Func{`0,Microsoft.EntityFrameworkCore.DbSet{`1}})')
  - [Context](#P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Context 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.Context')
  - [DbSet](#P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-DbSet 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.DbSet')
  - [Create(data)](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Create-`1- 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.Create(`1)')
  - [Delete(data)](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Delete-`1- 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.Delete(`1)')
  - [GetAll()](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-GetAll 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.GetAll')
  - [GetSingle(id)](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-GetSingle-`2- 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.GetSingle(`2)')
  - [SaveChanges()](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-SaveChanges 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.SaveChanges')
  - [Update(data)](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Update-`1- 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.Update(`1)')
- [ICrudRepository\`2](#T-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2')
  - [Create(data)](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Create-`0- 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2.Create(`0)')
  - [Delete(data)](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Delete-`0- 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2.Delete(`0)')
  - [GetAll()](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-GetAll 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2.GetAll')
  - [GetSingle(id)](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-GetSingle-`1- 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2.GetSingle(`1)')
  - [SaveChanges()](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-SaveChanges 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2.SaveChanges')
  - [Update(data)](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Update-`0- 'MarkSFrancis.Data.EFCore.Repositories.Interfaces.ICrudRepository`2.Update(`0)')
- [ISeed](#T-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed 'MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed')
  - [Seed()](#M-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed-Seed 'MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed.Seed')
- [SeedGroup](#T-MarkSFrancis-Data-EFCore-Seed-SeedGroup 'MarkSFrancis.Data.EFCore.Seed.SeedGroup')
  - [#ctor(seeds)](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-#ctor-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[]- 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.#ctor(MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed[])')
  - [#ctor(seeds)](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-#ctor-System-Collections-Generic-IEnumerable{MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed}- 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.#ctor(System.Collections.Generic.IEnumerable{MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed})')
  - [Seeds](#P-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seeds 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.Seeds')
  - [Add(seed)](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed- 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.Add(MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed)')
  - [Add(seeds)](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[]- 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.Add(MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed[])')
  - [Add(seeds)](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-System-Collections-Generic-IEnumerable{MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed}- 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.Add(System.Collections.Generic.IEnumerable{MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed})')
  - [Seed()](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seed 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.Seed')

<a name='assembly'></a>
# MarkSFrancis.Data.EFCore [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3'></a>
## CrudRepository\`3 [#](#T-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.EFCore.Repositories

##### Summary

Provides CRUD operations on data with a single primary key, via [](#N-Microsoft-EntityFrameworkCore 'Microsoft.EntityFrameworkCore')

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDbContext | The [DbContext](#T-Microsoft-EntityFrameworkCore-DbContext 'Microsoft.EntityFrameworkCore.DbContext') that `T` is stored in |
| T | The model this CRUD repository controls |
| TKey | The primary key for this model |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-#ctor-`0,System-Func{`0,Microsoft-EntityFrameworkCore-DbSet{`1}}-'></a>
### #ctor(context,accessor) `constructor` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-#ctor-`0,System-Func{`0,Microsoft-EntityFrameworkCore-DbSet{`1}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [CrudRepository\`3](#T-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [\`0](#T-`0 '`0') | The [DbContext](#T-Microsoft-EntityFrameworkCore-DbContext 'Microsoft.EntityFrameworkCore.DbContext') to use |
| accessor | [System.Func{\`0,Microsoft.EntityFrameworkCore.DbSet{\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,Microsoft.EntityFrameworkCore.DbSet{`1}}') | The [DbSet](#P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-DbSet 'MarkSFrancis.Data.EFCore.Repositories.CrudRepository`3.DbSet') to use |

<a name='P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Context'></a>
### Context `property` [#](#P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Context 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The DbContext

<a name='P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-DbSet'></a>
### DbSet `property` [#](#P-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-DbSet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The DbSet for the entities wrapped by this repository

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Create-`1-'></a>
### Create(data) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Create-`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commit `data` to the database, ready to save

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`1](#T-`1 '`1') | The data to commit |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Delete-`1-'></a>
### Delete(data) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Delete-`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commit a delete operation for a single item in the database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`1](#T-`1 '`1') | The item to delete |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-GetAll'></a>
### GetAll() `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-GetAll 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get all records of `T` from the database

##### Returns

All records of `T` in the database

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-GetSingle-`2-'></a>
### GetSingle(id) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-GetSingle-`2- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a single item from the database with the key `id`

##### Returns

The first matching item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`2](#T-`2 '`2') | The key of the item to get |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-SaveChanges'></a>
### SaveChanges() `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-SaveChanges 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Save all changes that have been committed

##### Returns

An asyncronous task representing the save operation

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Update-`1-'></a>
### Update(data) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-CrudRepository`3-Update-`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commit an update a single item in the database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`1](#T-`1 '`1') | The item to update |

<a name='T-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2'></a>
## ICrudRepository\`2 [#](#T-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.EFCore.Repositories.Interfaces

##### Summary

Provides an interface for CRUD operations on data

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The model this CRUD repository controls |
| TKey | The primary key for this model |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Create-`0-'></a>
### Create(data) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Create-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commit `data` to the database, ready to save

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data to commit |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Delete-`0-'></a>
### Delete(data) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Delete-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commit a delete operation for a single item in the database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The item to delete |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-GetAll'></a>
### GetAll() `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-GetAll 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get all records of `T` from the database

##### Returns

All records of `T` in the database

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-GetSingle-`1-'></a>
### GetSingle(id) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-GetSingle-`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a single item from the database with the key `id`

##### Returns

The first matching item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`1](#T-`1 '`1') | The key of the item to get |

<a name='M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-SaveChanges'></a>
### SaveChanges() `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-SaveChanges 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Save all changes that have been committed

##### Returns

An asyncronous task representing the save operation

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Update-`0-'></a>
### Update(data) `method` [#](#M-MarkSFrancis-Data-EFCore-Repositories-Interfaces-ICrudRepository`2-Update-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commit an update a single item in the database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The item to update |

<a name='T-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed'></a>
## ISeed [#](#T-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.EFCore.Seed.Interfaces

##### Summary

Provides an interface for asyncronous seeding of data

<a name='M-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed-Seed'></a>
### Seed() `method` [#](#M-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed-Seed 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The data to seed

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Data-EFCore-Seed-SeedGroup'></a>
## SeedGroup [#](#T-MarkSFrancis-Data-EFCore-Seed-SeedGroup 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.EFCore.Seed

##### Summary

A group of seeds, used to help setup and organise seed operations

<a name='M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-#ctor-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[]-'></a>
### #ctor(seeds) `constructor` [#](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-#ctor-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new seed group from a range of seeds

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seeds | [MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed[]](#T-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[] 'MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed[]') | The seed group to initalise from |

<a name='M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-#ctor-System-Collections-Generic-IEnumerable{MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed}-'></a>
### #ctor(seeds) `constructor` [#](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-#ctor-System-Collections-Generic-IEnumerable{MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new seed group from a range of seeds

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seeds | [System.Collections.Generic.IEnumerable{MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed}') | The seed group to initalise from |

<a name='P-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seeds'></a>
### Seeds `property` [#](#P-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seeds 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The collection of seeds in this seed group

<a name='M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed-'></a>
### Add(seed) `method` [#](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a single seed

##### Returns

This seed group

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seed | [MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed](#T-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed 'MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed') | The seed to add |

<a name='M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[]-'></a>
### Add(seeds) `method` [#](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a range of seeds

##### Returns

This seed group

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seeds | [MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed[]](#T-MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed[] 'MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed[]') | The range of seeds to add |

<a name='M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-System-Collections-Generic-IEnumerable{MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed}-'></a>
### Add(seeds) `method` [#](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Add-System-Collections-Generic-IEnumerable{MarkSFrancis-Data-EFCore-Seed-Interfaces-ISeed}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a range of seeds

##### Returns

This seed group

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seeds | [System.Collections.Generic.IEnumerable{MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{MarkSFrancis.Data.EFCore.Seed.Interfaces.ISeed}') | The range of seeds to add |

<a name='M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seed'></a>
### Seed() `method` [#](#M-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seed 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Run all the [Seeds](#P-MarkSFrancis-Data-EFCore-Seed-SeedGroup-Seeds 'MarkSFrancis.Data.EFCore.Seed.SeedGroup.Seeds')

##### Parameters

This method has no parameters.
