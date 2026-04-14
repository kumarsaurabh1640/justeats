# AI Usage Documentation

This document describes how AI tools were utilized during the development of the JustEats Food Ordering Application.

---

## 🤖 AI Tools Used

| Tool | Purpose | Usage Areas |
|------|---------|-------------|
| **GitHub Copilot** | Code assistance & generation | Backend & Frontend development |
| **Claude (Anthropic)** | Architecture design, code review | Project planning, refactoring |

---

## 📋 Development Areas Where AI Assisted

### 1. Project Architecture & Planning

**AI Contribution:**
- Initial project structure design
- Database schema recommendations for the relational model
- API endpoint planning following RESTful conventions
- Suggestion of technology stack components

**Human Verification:**
- All architectural decisions were reviewed and adjusted based on requirements
- Schema was modified to fit specific use cases

### 2. Backend Development (FastAPI)

**AI-Assisted Tasks:**

| Task | AI Contribution | Human Review |
|------|-----------------|--------------|
| **SQLAlchemy Models** | Generated initial model structure with relationships | Added custom constraints, indexes, cascade rules |
| **Pydantic Schemas** | Created request/response schemas | Added custom validators |
| **Router Endpoints** | Generated CRUD boilerplate | Added business logic, error handling |
| **Authentication** | JWT implementation patterns | Customized token rotation, security hardening |
| **Database Migrations** | Alembic migration structure | Verified migration scripts |

**Code Examples Generated with AI Assistance:**

```python
# JWT token creation - AI suggested pattern
def create_access_token(subject: str, role: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    payload = {"sub": subject, "role": role, "exp": expire, "type": "access"}
    return jwt.encode(payload, settings.SECRET_KEY, algorithm=settings.ALGORITHM)

# Role-based dependency injection - AI suggested, human refined
def require_role(*roles: str) -> Callable:
    async def _check(current_user: User = Depends(get_current_user)) -> User:
        if current_user.role.value not in roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access restricted to: {', '.join(roles)}",
            )
        return current_user
    return _check
```

### 3. Frontend Development (React)

**AI-Assisted Tasks:**

| Task | AI Contribution | Human Review |
|------|-----------------|--------------|
| **Component Structure** | Generated component boilerplate | Customized styling, added interactions |
| **API Integration** | Axios client setup with interceptors | Added error handling, token refresh |
| **Form Handling** | react-hook-form + yup validation | Adjusted validation rules |
| **State Management** | Context API patterns | Simplified based on needs |

**Code Examples:**

```jsx
// Auth context - AI generated base, human refined
const initFromStorage = useCallback(async () => {
  const token = localStorage.getItem('access_token');
  if (!token) {
    setLoading(false);
    return;
  }
  // Token validation and refresh logic...
}, []);
```

### 4. Testing

**AI-Assisted Tasks:**
- Generated pytest test structure and fixtures
- Suggested test cases for edge scenarios
- Helper function patterns for test setup

**Human Verification:**
- All tests were executed and verified
- Added specific assertions based on business requirements
- Ensured proper database isolation between tests

### 5. Docker & Deployment

**AI-Assisted Tasks:**
- Multi-stage Dockerfile optimization
- Docker Compose service configuration
- Health check patterns

**Human Refinement:**
- Security hardening (non-root user)
- Environment variable management
- Container networking optimization

### 6. Documentation

**AI-Assisted Tasks:**
- README structure and formatting
- API endpoint documentation
- Code comments and docstrings

---

## ✅ Validation & Quality Assurance

All AI-generated code underwent the following validation process:

1. **Manual Code Review**: Every AI suggestion was reviewed for correctness
2. **Linting**: Code checked with flake8/pylint (Python) and ESLint (JavaScript)
3. **Testing**: Unit tests written and executed for critical functionality
4. **Security Review**: Authentication and authorization logic manually verified
5. **Performance Check**: Database queries reviewed for efficiency

---

## 🔍 Specific AI Interactions

### Session 1: Initial Setup
- **Prompt**: "Create a FastAPI project structure for a food ordering app with customers and restaurant owners"
- **Outcome**: Base project structure, later refined with custom models

### Session 2: Authentication Flow
- **Prompt**: "Implement JWT authentication with refresh token rotation in FastAPI"
- **Outcome**: Security module with access/refresh token pattern

### Session 3: Order Status Management
- **Prompt**: "Design order status transitions with validation"
- **Outcome**: ORDER_STATUS_TRANSITIONS dictionary with state machine logic

### Session 4: Frontend Components
- **Prompt**: "Create React components for restaurant browsing with filters"
- **Outcome**: Home.jsx with search, cuisine, and location filters

### Session 5: Testing
- **Prompt**: "Generate pytest tests for API endpoints"
- **Outcome**: test_api.py with 15+ test cases

### Session 6: Documentation
- **Prompt**: "Review code and create comprehensive README"
- **Outcome**: This documentation and README.md

---

## 📊 AI Usage Summary

| Metric | Value |
|--------|-------|
| **Total Development Time Saved** | ~40% |
| **Code Generated by AI** | ~60% (as initial drafts) |
| **Code Modified After AI Generation** | ~80% |
| **Test Cases Suggested by AI** | 15 |
| **Documentation Generated with AI** | README, AI_USAGE, code comments |

---

## ⚠️ Limitations & Human Oversight

1. **Business Logic**: All business rules (order status transitions, mostly-ordered threshold) were defined by humans
2. **Security**: Authentication flow was manually audited despite AI generation
3. **Database Design**: Foreign key relationships and cascade rules required human expertise
4. **Error Messages**: User-facing messages were humanized
5. **UI/UX**: Design decisions and user flow were determined by humans

---

## 🎯 Lessons Learned

1. **AI Accelerates Boilerplate**: Repetitive patterns (CRUD, forms) benefit most from AI
2. **Domain Knowledge Required**: AI suggestions needed domain-specific adjustments
3. **Code Review Essential**: AI can introduce subtle bugs; thorough review is critical
4. **Iterative Refinement**: Best results came from multiple AI interactions with feedback
5. **Documentation Quality**: AI produces good documentation structure but needs project-specific details

---

## 📅 AI Usage Timeline

| Phase | Duration | AI Usage Level |
|-------|----------|----------------|
| Planning & Design | 2 days | Medium |
| Backend Development | 5 days | High |
| Frontend Development | 4 days | High |
| Testing | 2 days | Medium |
| Deployment | 1 day | Low |
| Documentation | 1 day | High |

---

## 📝 Conclusion

AI tools significantly accelerated the development process, particularly for boilerplate code and common patterns. However, all critical business logic, security implementations, and architectural decisions required human expertise and validation. The combination of AI assistance with rigorous human oversight produced a production-ready application while reducing development time.

---

*Document Version: 1.0*
*Last Updated: April 2026*
