basic tree/DAG-based representation for an expression;

simply dynamic array for pointer types

## 重要属性
```
	typedef CDynamicPtrArray<CExpression, CleanupRelease> DrgPexpr;

	// array of arrays of expression pointers
	typedef CDynamicPtrArray<DrgPexpr, CleanupRelease> DrgPdrgPexpr;
```