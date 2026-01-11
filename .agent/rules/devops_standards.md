# DevOps Standards

## Status

**Approval Status:** Active
**Comments:** Always-on DevOps and CI/CD rules

## CI/CD Gate Requirements

All pipelines must include these gates:

### Security Gates
- [ ] Secret scanning (pre-commit and in pipeline)
- [ ] Dependency vulnerability scan (SBOM generation)
- [ ] License compliance check
- [ ] Static analysis (SAST) for code issues

### Quality Gates
- [ ] Unit tests pass with minimum coverage
- [ ] Integration tests pass
- [ ] Linting and formatting checks
- [ ] Documentation generation (if applicable)

### AI-Specific Gates
- [ ] AI-BOM updated for model/dataset changes
- [ ] Prompt structure validation
- [ ] RAG source verification (if applicable)

## Deployment Patterns

### Container Hardening
- Use distroless or minimal base images
- Run as non-root user
- No secrets in images (use secret managers)
- Read-only filesystem where possible

### Network Security
- Default deny ingress/egress
- Explicit allowlists for required endpoints
- TLS for all internal communication
- Network segmentation for AI workloads

### Access Control
- Role-based access control (RBAC)
- Just-in-time access for privileged operations
- Audit logging for all administrative actions
- Regular credential rotation

## Monitoring Requirements

- Structured logging with redaction
- Real-time alerting for anomalies
- Cost tracking for AI API usage
- Performance metrics (latency, throughput)

## Incident Readiness

- Runbooks for common failure scenarios
- On-call rotation and escalation paths
- Post-incident review process
- Kill switches for agent systems
