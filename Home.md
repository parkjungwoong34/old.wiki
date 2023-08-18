# Frontend (정웅, 가은)
<details>
<summary> login/+page.server.ts </summary>    

```
import { type Actions, fail, redirect } from '@sveltejs/kit';
import { Logger } from 'tslog';
import * as api from '../../../lib/api';
const logger = new Logger({ name: 'login' });

export const load = async ({}) => {
	logger.debug(`load START`);
	logger.debug(`load END`);
};
```

</div>
</details>



