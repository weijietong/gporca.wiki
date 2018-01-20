Group of equivalent expressions in the Memo structure

## 重要属性

```
					// memory pool
			IMemoryPool *m_pmp;

			// id is used when printing memo contents
			ULONG m_ulId;

			// true if group hold scalar expressions
			BOOL m_fScalar;

			// hash join keys for outer child (only for scalar groups)
			DrgPexpr *m_pdrgpexprHashJoinKeysOuter;

			// hash join keys for inner child (only for scalar groups)
			DrgPexpr *m_pdrgpexprHashJoinKeysInner;

			// list of group expressions
			CList<CGroupExpression> m_listGExprs;

			// list of duplicate group expressions identified by group merge
			CList<CGroupExpression> m_listDupGExprs;

			// group derived properties
			CDrvdProp *m_pdp;

			// group stats
			IStatistics *m_pstats;

			// scalar expression for stat derivation
			CExpression *m_pexprScalar;

			// dummy cost context used in scalar groups for plan enumeration
			CCostContext *m_pccDummy;

			// pointer to group containing the group expressions
			// of all duplicate groups
			CGroup *m_pgroupDuplicate;

			// map of processed links
			LinkMap *m_plinkmap;

			// map of computed stats during costing
			StatsMap *m_pstatsmap;

			// mutex for locking stats map when adding a new entry
			CMutex m_mutexStats;


			// hashtable of optimization contexts
			ShtOC m_sht;

			// spin lock to protect operations on expression list
			CSpinlockGroup m_slock;

			// number of group expressions
			ULONG m_ulGExprs;

			// map of cost lower bounds
			CostMap *m_pcostmap;

			// number of optimization contexts
			volatile ULONG_PTR m_ulpOptCtxts;

			// current state
			EState m_estate;

			// maximum optimization level of member group expressions
			EOptimizationLevel m_eolMax;

			// were new logical operators added to the group?
			BOOL m_fHasNewLogicalOperators;

			// the id of the CTE producer (if any)
			ULONG m_ulCTEProducerId;

			// does the group have any CTE consumer
			BOOL m_fCTEConsumer;

			// exploration job queue
			CJobQueue m_jqExploration;

			// implementation job queue
			CJobQueue m_jqImplementation;



```