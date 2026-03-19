# Email Service

ShareThumb uses SendGrid for transactional emails. The email service is implemented in `libs/common/src/email/email.service.ts`.

## Configuration

Add the following to your `.env`:

```bash
SENDGRID_API_KEY=your-api-key
SENDGRID_FROM_EMAIL=your-email
SENDGRID_FROM_NAME=ShareThumb
SENDGRID_BASIC_TEMPLATE_ID=template-id
```

The `SENDGRID_BASIC_TEMPLATE_ID` refers to a SendGrid dynamic template with the following variables:

| Variable | Description |
|----------|-------------|
| `subject` | Email subject line |
| `title` | Email title/heading (optional) |
| `content` | Email body content (HTML supported) |
| `cta_link` | Call-to-action button URL (optional) |
| `cta_label` | Call-to-action button text (optional) |

## Usage

### Setup

Import `CommonModule` in your module:

```typescript
import { CommonModule } from '@app/common/common.module';

@Module({
  imports: [CommonModule],
})
export class YourModule {}
```

Inject `EmailService`:

```typescript
import { EmailService } from '@app/common/email/email.service';

constructor(private emailService: EmailService) {}
```

### Send Admin Notification

Sends an email to the admin address defined in `SHARETHUMB_ADMIN_EMAIL`:

```typescript
await this.emailService.sendAdminEmail('Subject', 'HTML <strong>content</strong>');
```

### Send Basic Email

Uses the SendGrid template:

```typescript
this.emailService.setTo('recipient@example.com');
this.emailService.setSubject('Welcome to ShareThumb');
this.emailService.setContent('Your account is ready.');
await this.emailService.sendBasicEmail();
```

With optional title and CTA:

```typescript
this.emailService.setTo('recipient@example.com');
this.emailService.setSubject('Welcome');
this.emailService.setContent('Your account is ready.');
await this.emailService.sendBasicEmail(
  'Welcome to ShareThumb',           // title
  'https://sharethumb.io/dashboard',  // cta_link
  'Go to Dashboard'                   // cta_label
);
```

### Send Custom Email

Without a template:

```typescript
this.emailService.setTo('recipient@example.com');
this.emailService.setSubject('Custom Email');
this.emailService.setContent('<h1>Hello</h1>');
await this.emailService.send();
```

With a custom template:

```typescript
this.emailService.setTo('recipient@example.com');
this.emailService.setSubject('Custom Email');
this.emailService.setTemplateId('d-abc123');
this.emailService.setTemplateData({ name: 'John', plan: 'Pro' });
await this.emailService.send();
```

## Notes

- The service automatically resets `to`, `subject`, `content`, `templateId`, and `templateData` after each send — no manual cleanup needed.
- If using a template, you don't need to call `setContent`.
- The `AppController` has a `POST /emailTest` endpoint for testing. It requires a `validator` body parameter matching the `JWT_ACCESS_SECRET` environment variable to prevent abuse.
