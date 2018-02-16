## definition

Memo lookup table for dynamic programming


## property

```
			// definition of hash table key accessor
			typedef
					CSyncHashtableAccessByKey<
						CGroupExpression, // entry
						CGroupExpression, // search key
						CSpinlockMemo> ShtAcc;

			// definition of hash table iterator
			typedef
					CSyncHashtableIter<
						CGroupExpression, // entry
						CGroupExpression, // search key
						CSpinlockMemo> ShtIter;

			// definition of hash table iterator accessor
			typedef
					CSyncHashtableAccessByIter<
						CGroupExpression, // entry
						CGroupExpression, // search key
						CSpinlockMemo> ShtAccIter;

			// memory pool
			IMemoryPool *m_pmp;
		
			// id counter for groups
			CAtomicULONG m_aul;

			// root group
			CGroup *m_pgroupRoot;

			// number of groups
			volatile ULONG_PTR m_ulpGrps;

			// tree map of member group expressions
			MemoTreeMap *m_pmemotmap;

			// list of groups
			CSyncList<CGroup> m_listGroups;

			// hashtable of all group expressions
			CSyncHashtable<
				CGroupExpression, // entry
				CGroupExpression, // search key
				CSpinlockMemo> m_sht;


```