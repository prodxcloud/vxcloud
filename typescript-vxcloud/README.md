# vxcloud · TypeScript SDK alias

`vxcloud` is the unscoped brand-name alias for [`@vxcloud/sdk`](https://www.npmjs.com/package/@vxcloud/sdk). It re-exports the same typed ESM/CommonJS surface and pins the matching SDK release.

```bash
npm install vxcloud@2026.12.7
```

```ts
import { VxCloud } from 'vxcloud';
const client = new VxCloud({ apiKey: process.env.VX_API_KEY });
```

The canonical package remains `@vxcloud/sdk`; choose either name for the same API.

Maintained by [Joel O. Wembo](https://www.linkedin.com/in/joelwembo/) · [vxcloud.io](https://vxcloud.io) · Apache-2.0.
