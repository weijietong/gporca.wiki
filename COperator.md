base class for all operators

## 重要属性
```
// operator id that is unique over all instances of all operator types
			// for the current query
			ULONG m_ulOpId;
			
			// memory pool for internal allocations
			IMemoryPool *m_pmp;
		
			// is pattern of xform
			BOOL m_fPattern;
```

## 枚举
```
			// identification
			enum EOperatorId
			{
				EopLogicalGet,
				EopLogicalExternalGet,
				EopLogicalIndexGet,
				EopLogicalBitmapTableGet,
				EopLogicalSelect,
				EopLogicalUnion,
				EopLogicalUnionAll,
				EopLogicalIntersect,
				EopLogicalIntersectAll,
				EopLogicalDifference,
				EopLogicalDifferenceAll,
				EopLogicalInnerJoin,
				EopLogicalNAryJoin,
				EopLogicalLeftOuterJoin,
				EopLogicalLeftSemiJoin,
				EopLogicalLeftAntiSemiJoin,
				EopLogicalLeftAntiSemiJoinNotIn,
				EopLogicalFullOuterJoin,
				EopLogicalGbAgg,
				EopLogicalGbAggDeduplicate,
				EopLogicalLimit,
				EopLogicalProject,
				EopLogicalRename,
				EopLogicalInnerApply,
				EopLogicalInnerCorrelatedApply,
				EopLogicalInnerIndexApply,
				EopLogicalLeftOuterApply,
				EopLogicalLeftOuterCorrelatedApply,
				EopLogicalLeftSemiApply,
				EopLogicalLeftSemiCorrelatedApply,
				EopLogicalLeftSemiApplyIn,
				EopLogicalLeftSemiCorrelatedApplyIn,
				EopLogicalLeftAntiSemiApply,
				EopLogicalLeftAntiSemiCorrelatedApply,
				EopLogicalLeftAntiSemiApplyNotIn,
				EopLogicalLeftAntiSemiCorrelatedApplyNotIn,
				EopLogicalConstTableGet,
				EopLogicalDynamicGet,
				EopLogicalDynamicIndexGet,
				EopLogicalSequence,
				EopLogicalTVF,
				EopLogicalCTEAnchor,
				EopLogicalCTEProducer,
				EopLogicalCTEConsumer,
				EopLogicalSequenceProject,
				EopLogicalInsert,
				EopLogicalDelete,
				EopLogicalUpdate,
				EopLogicalDML,
				EopLogicalSplit,
				EopLogicalRowTrigger,
				EopLogicalPartitionSelector,
				EopLogicalAssert,
				EopLogicalMaxOneRow,
				
				EopScalarCmp,
				EopScalarIsDistinctFrom,
				EopScalarIdent,
				EopScalarProjectElement,
				EopScalarProjectList,
				EopScalarConst,
				EopScalarBoolOp,
				EopScalarFunc,
				EopScalarMinMax,
				EopScalarAggFunc,
				EopScalarWindowFunc,
				EopScalarOp,
				EopScalarNullIf,
				EopScalarNullTest,
				EopScalarBooleanTest,
				EopScalarIf,
				EopScalarSwitch,
				EopScalarSwitchCase,
				EopScalarCaseTest,
				EopScalarCast,
				EopScalarCoerceToDomain,
				EopScalarCoerceViaIO,
				EopScalarArrayCoerceExpr,
				EopScalarCoalesce,
				EopScalarArray,
				EopScalarArrayCmp,
				EopScalarArrayRef,
				EopScalarArrayRefIndexList,
				
				EopScalarAssertConstraintList,
				EopScalarAssertConstraint,
				
				EopScalarSubquery,
				EopScalarSubqueryAny,
				EopScalarSubqueryAll,
				EopScalarSubqueryExists,
				EopScalarSubqueryNotExists,
				
				EopScalarDMLAction,

				EopScalarBitmapIndexProbe,
				EopScalarBitmapBoolOp,

				EopPhysicalTableScan,
				EopPhysicalExternalScan,
				EopPhysicalIndexScan,
				EopPhysicalBitmapTableScan,
				EopPhysicalFilter,
				EopPhysicalInnerNLJoin,
				EopPhysicalInnerIndexNLJoin,
				EopPhysicalCorrelatedInnerNLJoin,
				EopPhysicalLeftOuterNLJoin,
				EopPhysicalCorrelatedLeftOuterNLJoin,
				EopPhysicalLeftSemiNLJoin,
				EopPhysicalCorrelatedLeftSemiNLJoin,
				EopPhysicalCorrelatedInLeftSemiNLJoin,
				EopPhysicalLeftAntiSemiNLJoin,
				EopPhysicalCorrelatedLeftAntiSemiNLJoin,
				EopPhysicalLeftAntiSemiNLJoinNotIn,
				EopPhysicalCorrelatedNotInLeftAntiSemiNLJoin,
				EopPhysicalDynamicTableScan,
				EopPhysicalSequence,
				EopPhysicalTVF,
				EopPhysicalCTEProducer,
				EopPhysicalCTEConsumer,
				EopPhysicalSequenceProject,
				EopPhysicalDynamicIndexScan,
				
				EopPhysicalInnerHashJoin,
				EopPhysicalLeftOuterHashJoin,
				EopPhysicalLeftSemiHashJoin,
				EopPhysicalLeftAntiSemiHashJoin,
				EopPhysicalLeftAntiSemiHashJoinNotIn,
				
				EopPhysicalMotionGather,
				EopPhysicalMotionBroadcast,
				EopPhysicalMotionHashDistribute,
				EopPhysicalMotionRoutedDistribute,
				EopPhysicalMotionRandom,
				
				EopPhysicalHashAgg,
				EopPhysicalHashAggDeduplicate,
				EopPhysicalStreamAgg,
				EopPhysicalStreamAggDeduplicate,
				EopPhysicalScalarAgg,

				EopPhysicalSerialUnionAll,
				EopPhysicalParallelUnionAll,

				EopPhysicalSort,
				EopPhysicalLimit,
				EopPhysicalComputeScalar,
				EopPhysicalSpool,
				EopPhysicalPartitionSelector,
				EopPhysicalPartitionSelectorDML,
				
				EopPhysicalConstTableGet,
				
				EopPhysicalDML,
				EopPhysicalSplit,
				EopPhysicalRowTrigger,
				
				EopPhysicalAssert,
				
				EopPatternTree,
				EopPatternLeaf,
				EopPatternMultiLeaf,
				EopPatternMultiTree,
				
				EopLogicalDynamicBitmapTableGet,
				EopPhysicalDynamicBitmapTableScan,

				EopSentinel
			};
						
			// aggregate type
			enum EGbAggType
				{
				EgbaggtypeGlobal,       // global group by aggregate
				EgbaggtypeLocal, 		// local group by aggregate
				EgbaggtypeIntermediate, // intermediate group by aggregate

				EgbaggtypeSentinel
				};

			// coercion form
			enum ECoercionForm
			{
				EcfExplicitCall,		// display as a function call
				EcfExplicitCast,		// display as an explicit cast
				EcfImplicitCast,		// implicit cast, so hide it
				EcfDontCare				// don't care about display
			};


```
