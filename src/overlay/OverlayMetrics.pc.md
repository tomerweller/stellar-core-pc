## Pseudocode: stellar-core/src/overlay/OverlayMetrics.cpp

Pure metrics registration — the constructor initializes
all overlay metric counters, meters, timers, and
histograms. No logic beyond metric creation.

### constructor

```
OverlayMetrics(app):
  "--- message I/O meters ---"
  mMessageRead       = meter("overlay.message.read")
  mMessageWrite      = meter("overlay.message.write")
  mMessageDrop       = meter("overlay.message.drop")
  mAsyncRead         = meter("overlay.async.read")
  mAsyncWrite        = meter("overlay.async.write")
  mByteRead          = meter("overlay.byte.read")
  mByteWrite         = meter("overlay.byte.write")
  mErrorRead         = meter("overlay.error.read")
  mErrorWrite        = meter("overlay.error.write")

  "--- timeout meters ---"
  mTimeoutIdle       = meter("overlay.timeout.idle")
  mTimeoutStraggler  = meter("overlay.timeout.straggler")

  "--- connection timers ---"
  mConnectionLatencyTimer
                     = timer("overlay.connection.latency")
  mConnectionReadThrottle
                     = timer("overlay.connection.read-throttle")
  mConnectionFloodThrottle
                     = timer("overlay.connection.flood-throttle")

  "--- item-fetcher meter ---"
  mItemFetcherNextPeer
                     = meter("overlay.item-fetcher.next-peer")

  "--- recv timers (per message type) ---"
  mRecvErrorTimer    = timer("overlay.recv.error")
  mRecvHelloTimer    = timer("overlay.recv.hello")
  mRecvAuthTimer     = timer("overlay.recv.auth")
  mRecvDontHaveTimer = timer("overlay.recv.dont-have")
  mRecvPeersTimer    = timer("overlay.recv.peers")
  mRecvGetTxSetTimer = timer("overlay.recv.get-txset")
  mRecvTxSetTimer    = timer("overlay.recv.txset")
  mRecvTransactionAccumulator
                     = counter("overlay.recv-transaction.sum")
  mRecvTransactionCounter
                     = counter("overlay.recv-transaction.count")
  mRecvGetSCPQuorumSetTimer
                     = timer("overlay.recv.get-scp-qset")
  mRecvSCPQuorumSetTimer
                     = timer("overlay.recv.scp-qset")
  mRecvSCPMessageTimer
                     = timer("overlay.recv.scp-message")
  mRecvGetSCPStateTimer
                     = timer("overlay.recv.get-scp-state")
  mRecvSendMoreTimer = timer("overlay.recv.send-more")
  mRecvSCPPrepareTimer
                     = timer("overlay.recv.scp-prepare")
  mRecvSCPConfirmTimer
                     = timer("overlay.recv.scp-confirm")
  mRecvSCPNominateTimer
                     = timer("overlay.recv.scp-nominate")
  mRecvSCPExternalizeTimer
                     = timer("overlay.recv.scp-externalize")
  mRecvSurveyRequestTimer
                     = timer("overlay.recv.survey-request")
  mRecvSurveyResponseTimer
                     = timer("overlay.recv.survey-response")
  mRecvStartSurveyCollectingTimer
                     = timer("overlay.recv.start-survey-collecting")
  mRecvStopSurveyCollectingTimer
                     = timer("overlay.recv.stop-survey-collecting")
  mRecvFloodAdvertTimer
                     = timer("overlay.recv.flood-advert")
  mRecvFloodDemandTimer
                     = timer("overlay.recv.flood-demand")
  mRecvTxBatchTimer  = timer("overlay.recv.tx-batch")

  "--- write queue delay timers ---"
  mMessageDelayInWriteQueueTimer
                     = timer("overlay.delay.write-queue")
  mMessageDelayInAsyncWriteTimer
                     = timer("overlay.delay.async-write")

  "--- outbound queue delay timers ---"
  mOutboundQueueDelaySCP
                     = timer("overlay.outbound-queue.scp")
  mOutboundQueueDelayTxs
                     = timer("overlay.outbound-queue.tx")
  mOutboundQueueDelayAdvert
                     = timer("overlay.outbound-queue.advert")
  mOutboundQueueDelayDemand
                     = timer("overlay.outbound-queue.demand")

  "--- outbound queue drop meters ---"
  mOutboundQueueDropSCP
                     = meter("overlay.outbound-queue.drop-scp")
  mOutboundQueueDropTxs
                     = meter("overlay.outbound-queue.drop-tx")
  mOutboundQueueDropAdvert
                     = meter("overlay.outbound-queue.drop-advert")
  mOutboundQueueDropDemand
                     = meter("overlay.outbound-queue.drop-demand")

  "--- send meters (per message type) ---"
  mSendErrorMeter    = meter("overlay.send.error")
  mSendHelloMeter    = meter("overlay.send.hello")
  mSendAuthMeter     = meter("overlay.send.auth")
  mSendDontHaveMeter = meter("overlay.send.dont-have")
  mSendPeersMeter    = meter("overlay.send.peers")
  mSendGetTxSetMeter = meter("overlay.send.get-txset")
  mSendTransactionMeter
                     = meter("overlay.send.transaction")
  mSendTxSetMeter    = meter("overlay.send.txset")
  mSendGetSCPQuorumSetMeter
                     = meter("overlay.send.get-scp-qset")
  mSendSCPQuorumSetMeter
                     = meter("overlay.send.scp-qset")
  mSendSCPMessageSetMeter
                     = meter("overlay.send.scp-message")
  mSendGetSCPStateMeter
                     = meter("overlay.send.get-scp-state")
  mSendSendMoreMeter = meter("overlay.send.send-more")
  mSendSurveyRequestMeter
                     = meter("overlay.send.survey-request")
  mSendSurveyResponseMeter
                     = meter("overlay.send.survey-response")
  mSendStartSurveyCollectingMeter
                     = meter("overlay.send.start-survey-collecting")
  mSendStopSurveyCollectingMeter
                     = meter("overlay.send.stop-survey-collecting")
  mSendFloodAdvertMeter
                     = meter("overlay.send.flood-advert")
  mSendFloodDemandMeter
                     = meter("overlay.send.flood-demand")

  "--- flood metrics ---"
  mMessagesDemanded  = meter("overlay.flood.demanded")
  mMessagesFulfilledMeter
                     = meter("overlay.flood.fulfilled")
  mBannedMessageUnfulfilledMeter
                     = meter("overlay.flood.unfulfilled-banned")
  mUnknownMessageUnfulfilledMeter
                     = meter("overlay.flood.unfulfilled-unknown")
  mTxPullLatency     = timer("overlay.flood.tx-pull-latency")
  mPeerTxPullLatency = timer("overlay.flood.peer-tx-pull-latency")
  mDemandTimeouts    = meter("overlay.demand.timeout")
  mPulledRelevantTxs = meter("overlay.flood.relevant-txs")
  mPulledIrrelevantTxs
                     = meter("overlay.flood.irrelevant-txs")
  mAbandonedDemandMeter
                     = meter("overlay.flood.abandoned-demands")

  "--- general counters ---"
  mMessagesBroadcast = meter("overlay.message.broadcast")
  mPendingPeersSize  = counter("overlay.connection.pending")
  mAuthenticatedPeersSize
                     = counter("overlay.connection.authenticated")
  mUniqueFloodBytesRecv
                     = meter("overlay.flood.unique-recv")
  mDuplicateFloodBytesRecv
                     = meter("overlay.flood.duplicate-recv")
  mUniqueFetchBytesRecv
                     = meter("overlay.fetch.unique-recv")
  mDuplicateFetchBytesRecv
                     = meter("overlay.fetch.duplicate-recv")
  mTxBatchSizeHistogram
                     = histogram("overlay.flood.tx-batch-size")
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 178    | 148        |
| Functions     | 1      | 1          |
