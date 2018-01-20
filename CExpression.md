basic tree/DAG-based representation for an expression;

simply dynamic array for pointer types

## 重要属性
```
				// memory pool
			IMemoryPool *m_pmp;
			
			// operator class
			COperator *m_pop;
			
			// array of children
			DrgPexpr *m_pdrgpexpr;

			// derived relational properties
			CDrvdPropRelational *m_pdprel;

			// derived stats
			IStatistics *m_pstats;

			// required plan properties
			CReqdPropPlan *m_prpp;

			// derived physical properties
			CDrvdPropPlan *m_pdpplan;

			// derived scalar properties
			CDrvdPropScalar *m_pdpscalar;

			// group reference to Memo
			CGroupExpression *m_pgexpr;

			// cost of physical expression node when copied out of the memo
			CCost m_cost;

			// id of origin group, used for debugging expressions extracted from memo
			ULONG m_ulOriginGrpId;

			// id of origin group expression, used for debugging expressions extracted from memo
			ULONG m_ulOriginGrpExprId;

```