# Performance Testing Checklist

## Targets first
- [ ] Concurrent users, TPS/QPS, response time (P95/P99), error-rate ceiling, duration
- [ ] No target = numbers without a conclusion

## Scenario order
1. Single-user baseline
2. Step load to find the knee point
3. Sustained target load
4. Peak / spike (e.g. morning login rush)
5. Soak / endurance

## Watch while running
- [ ] App CPU/memory, database, cache, message queue, server resources
- [ ] Rate limits and lockout policies that load tests can trigger by accident
- [ ] Test accounts isolated from production lockout rules

## Conclusion format
At X concurrency, P95 = Y ms, error rate = Z%. Bottleneck: ___. Recommendation: ___.
Attach reproducible scripts and data scale.
