# 📖 Design System & Component Guide

## CSS Classes Reference

### Cards

#### Basic Card
```html
<div class="card">
  <div class="card-header">Header</div>
  <div class="card-body">Content</div>
</div>
```

#### Hover Card (with elevation effect)
```html
<div class="card card-hover">
  <!-- Content -->
</div>
```

#### Book Card
```html
<div class="book-card">
  <div class="book-card-image" style="position: relative;">
    <img src="book.jpg" alt="Book">
    <div class="book-badge">NEW</div>
    <div class="book-card-overlay">
      <button class="btn btn-white">Quick View</button>
    </div>
  </div>
  <div class="book-card-body">
    <h6 class="book-title">Book Title</h6>
    <p class="book-author">Author Name</p>
    <div class="book-rating">⭐⭐⭐⭐⭐ (5)</div>
    <div>
      <span class="book-original-price">50.000₫</span>
      <span class="book-price">35.000₫</span>
    </div>
    <div class="book-action">
      <button class="btn btn-primary btn-sm w-100">Add to Cart</button>
    </div>
  </div>
</div>
```

### Stat Cards

```html
<div class="stat-box">
  <div class="stat-icon">📚</div>
  <div class="stat-value">1,234</div>
  <div class="stat-label">Total Books</div>
</div>
```

### Badges

#### Status Badges
```html
<!-- Success -->
<span class="badge badge-success">Active</span>

<!-- Danger -->
<span class="badge badge-danger">Inactive</span>

<!-- Warning -->
<span class="badge badge-warning">Pending</span>

<!-- Info -->
<span class="badge badge-info">Processing</span>
```

### Forms

#### Basic Form Group
```html
<div class="form-group">
  <label class="form-label">Username *</label>
  <input class="form-control" type="text" required>
</div>
```

#### Form with Icon
```html
<div class="input-with-icon">
  <i class="bi bi-search"></i>
  <input type="text" class="form-control" placeholder="Search...">
</div>
```

#### Search Bar
```html
<div class="search-bar">
  <i class="bi bi-search"></i>
  <input type="text" class="form-control" placeholder="Search books...">
</div>
```

### Tables

#### Enhanced Table
```html
<table class="table table-enhanced">
  <thead>
    <tr>
      <th>Column 1</th>
      <th>Column 2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Data 1</td>
      <td>Data 2</td>
    </tr>
  </tbody>
</table>
```

### Buttons

#### Primary Button
```html
<button class="btn btn-primary">Click me</button>
```

#### Gradient Button
```html
<button class="btn btn-gradient">Gradient Button</button>
```

#### Outline Button
```html
<button class="btn btn-outline-gradient">Outline</button>
```

#### Button Sizes
```html
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Medium (default)</button>
<button class="btn btn-primary btn-lg">Large</button>
```

### Spinners

#### Gradient Spinner
```html
<div class="spinner-border spinner-gradient" role="status">
  <span class="visually-hidden">Loading...</span>
</div>
```

### Empty State

```html
<div class="empty-state">
  <div class="empty-state-icon">📭</div>
  <h5 class="empty-state-title">No items found</h5>
  <p class="empty-state-text">Try adjusting your filters or search terms</p>
  <button class="btn btn-primary">Go back</button>
</div>
```

### Modals

#### Enhanced Modal
```html
<div class="modal fade" id="exampleModal">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header modal-header-gradient">
        <h5 class="modal-title">Modal Title</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        <!-- Content -->
      </div>
      <div class="modal-footer">
        <button class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
        <button class="btn btn-primary">Save</button>
      </div>
    </div>
  </div>
</div>
```

### Navigation

#### Navbar with Dropdown
```html
<nav class="navbar navbar-expand-lg navbar-light">
  <div class="container-xl">
    <a class="navbar-brand" href="#">📚 BookStore</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item">
          <a class="nav-link" href="#">Home</a>
        </li>
        <li class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">Dropdown</a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="#">Item 1</a></li>
            <li><a class="dropdown-item" href="#">Item 2</a></li>
          </ul>
        </li>
      </ul>
    </div>
  </div>
</nav>
```

### Section Headers

```html
<div class="section-header">
  <h2>Featured Books</h2>
  <p>Check out our latest additions</p>
</div>
```

### Alerts

#### Alert Styles
```html
<div class="alert alert-success">
  <i class="bi bi-check-circle"></i> Success!
</div>

<div class="alert alert-danger">
  <i class="bi bi-exclamation-circle"></i> Error!
</div>

<div class="alert alert-warning">
  <i class="bi bi-exclamation-triangle"></i> Warning!
</div>

<div class="alert alert-info">
  <i class="bi bi-info-circle"></i> Information
</div>
```

### Animations

#### Fade In (Default)
```html
<div class="fade-in">Content appears here</div>
```

#### Card Hover
```html
<div class="card-hover">
  Scales and elevates on hover
</div>
```

---

## Color Variables (CSS)

In your CSS, use these variables:

```css
:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --primary-light: #dbeafe;
  --secondary: #7c3aed;
  --success: #10b981;
  --danger: #ef4444;
  --warning: #f59e0b;
  --info: #06b6d4;
  
  --gray-50: #f8fafc;
  --gray-100: #f1f5f9;
  --gray-900: #0f172a;
  
  --radius: .75rem;
  --radius-lg: 1rem;
}
```

### Example Usage
```css
.my-button {
  background: var(--primary);
  border-radius: var(--radius-lg);
  color: var(--gray-50);
}
```

---

## Responsive Utilities

### Utility Classes
```html
<!-- Gap utilities -->
<div class="gap-lg">Large gap between items</div>

<!-- Shadow utilities -->
<div class="shadow-sm">Small shadow</div>
<div class="shadow-md">Medium shadow</div>

<!-- Rounded utilities -->
<div class="rounded-lg">Large border radius</div>
```

### Responsive Breakpoints
```html
<!-- Hide on mobile, show on tablet+ -->
<div class="d-none d-md-block">Tablet content</div>

<!-- Show on mobile, hide on tablet+ -->
<div class="d-md-none">Mobile content</div>

<!-- Bootstrap grid system -->
<div class="row g-3">
  <div class="col-md-6 col-lg-4">Card 1</div>
  <div class="col-md-6 col-lg-4">Card 2</div>
  <div class="col-md-6 col-lg-4">Card 3</div>
</div>
```

---

## JavaScript Helpers

### Show Toast Notification
```javascript
// Success
showToast('Action completed!', 'success');

// Danger
showToast('An error occurred', 'danger');

// Warning
showToast('Please be careful', 'warning');

// Info
showToast('Here is some info', 'info');
```

### Loading States
```javascript
// Show loading spinner
showLoading();

// Hide loading spinner
hideLoading();
```

### User Authentication
```javascript
// Get current user
const user = getUser();
// Returns: { id: 1, username: 'john', full_name: 'John Doe', ... }

// Get user role
const role = getUserRole();
// Returns: 'customer', 'staff', or 'manager'

// Set user (on login)
setUser(userData, 'customer');

// Logout
logoutUser();
```

### API Calls
```javascript
// GET request
const data = await apiFetch('/api/books/');

// POST request
const newBook = await apiFetch('/api/books/', {
  method: 'POST',
  body: { title: 'My Book', author: 'Me' }
});

// Error handling
try {
  const data = await apiFetch('/api/endpoint/');
} catch (error) {
  console.log(error.status); // HTTP status
  console.log(error.data);   // Response data
}
```

### Format Utilities
```javascript
// Format currency
formatMoney(15000);  // "15.000₫"

// Format date
formatDate('2026-03-15');  // "15/03/2026"

// Escape HTML (prevent XSS)
escapeHtml('<script>alert("xss")</script>');
// Returns: "&lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;"

// Status badge (colored label)
statusBadge('completed');  // HTML: <span class="badge bg-success">✓ Hoàn thành</span>
```

---

## Common Patterns

### Loading Page
```html
<div id="loading" class="show">
  <div class="spinner"></div>
</div>
```

### Empty State
```html
<div class="empty-state">
  <div class="empty-state-icon">📚</div>
  <h5 class="empty-state-title">No books found</h5>
  <p class="empty-state-text">Try searching for a different keyword</p>
</div>
```

### Product Grid
```html
<div class="row g-3">
  <!-- Multiple book cards -->
  <div class="col-md-6 col-lg-4">
    <div class="book-card">...</div>
  </div>
</div>
```

---

## Accessibility Tips

1. **Use semantic HTML**
   ```html
   <button>Click me</button>  <!-- Good -->
   <div onclick="...">Click</div>  <!-- Bad -->
   ```

2. **Add alt text to images**
   ```html
   <img src="book.jpg" alt="Book Title by Author">
   ```

3. **Use ARIA labels**
   ```html
   <button aria-label="Close menu">✕</button>
   ```

4. **Color contrast**
   - Minimum ratio 4.5:1 for text
   - Use color + icons (not just color)

5. **Keyboard navigation**
   - All interactive elements should be keyboard accessible
   - Use `tabindex` sparingly

---

## Performance Tips

1. **Lazy load images**
   ```html
   <img src="book.jpg" loading="lazy" alt="Book">
   ```

2. **Use CSS instead of JS**
   - Prefer CSS hover effects
   - Use CSS animations

3. **Optimize assets**
   - Minify CSS/JS
   - Compress images
   - Use CDN for libraries

4. **Reduce DOM queries**
   ```javascript
   // Bad
   document.getElementById('id').innerHTML = '';
   document.getElementById('id').style.color = 'red';
   
   // Good
   const el = document.getElementById('id');
   el.innerHTML = '';
   el.style.color = 'red';
   ```

---

## Troubleshooting

### Navbar not sticky
- Check `position: sticky` CSS
- Ensure parent has no `overflow: hidden`

### Modal backdrop wrong color
- Verify modal-header-gradient class
- Check z-index layering

### Sidebar not hiding on mobile
- Confirm media query: `@media(max-width:991px)`
- Test in responsive mode (F12)

### Cards not hovering
- Add `class="card-hover"` to card
- Check CSS is loaded

### Colors not applying
- Use CSS variables: `var(--primary)`
- Check CSS file link in base.html

---

## Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14.1+
- ✅ Edge 90+
- ⚠️ IE 11 (Limited support)

---

**Last Updated**: March 15, 2026
