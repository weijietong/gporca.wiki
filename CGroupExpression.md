Equivalent of CExpression inside Memo structure,Expression representation inside Memo structure
	
## 重要属性

```
			// memory pool
			IMemoryPool *m_pmp;

			// definition of context hash table accessor
			typedef
				CSyncHashtableAccessByKey<
					CCostContext, // entry
					OPTCTXT_PTR, // search key
					CSpinlockCC> ShtAcc;

			// definition of context hash table iter
			typedef
				CSyncHashtableIter<
					CCostContext, // entry
					OPTCTXT_PTR, // search key
					CSpinlockCC> ShtIter;

			// definition of context hash table iter accessor
			typedef
				CSyncHashtableAccessByIter<
					CCostContext, // entry
					OPTCTXT_PTR, // search key
					CSpinlockCC> ShtAccIter;

			// map of partial plans to their costs
			typedef CHashMap<CPartialPlan, CCost, CPartialPlan::UlHash, CPartialPlan::FEqual,
						CleanupRelease<CPartialPlan>, CleanupDelete<CCost> > PartialPlanCostMap;


			// expression id
			ULONG m_ulId;

			// duplicate group expression
			CGroupExpression *m_pgexprDuplicate;
		
			// operator class
			COperator *m_pop;
			
			// array of child groups
			DrgPgroup *m_pdrgpgroup;
			
			// sorted array of children groups for faster comparison 
			// of order-insensitive operators
			DrgPgroup *m_pdrgpgroupSorted;
			
			// back pointer to group
			CGroup *m_pgroup;
			
			// id of xform that generated group expression
			CXform::EXformId m_exfidOrigin;

			// group expression that generated current group expression via xform
			CGroupExpression *m_pgexprOrigin;

			// flag to indicate if group expression was created as a node at some
			// intermediate level when origin expression was inserted to memo
			BOOL m_fIntermediate;

			// state of group expression
			EState m_estate;

			// optimization level
			EOptimizationLevel m_eol;

			// map of partial plans to their cost lower bound
			PartialPlanCostMap *m_ppartialplancostmap;

			// hashtable of cost contexts
			ShtCC m_sht;

```