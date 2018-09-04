# scatter-js 修改

# 说明
> 这里列出的方法都由三方应用调用，封装的js通过向native app发送消息的方式，把三方应用的传参带给native app，
经由native app处理得到结果后调用挂载到window对象的executeCallback方法，将结果传给封装的js，再由封装的
js返回native app处理后得到的结果给三方应用。

> native app成功注入js后，调用window对象上的sendLoaded方法，发送scatterLoaded事件，通知三方应用scatter对象已经准备就绪。

## 向native app发送消息的方式
```
// 传参格式
const params = {
    id: xxx,
    type: 'xxx',
    paload: {
        ...
    }
}
// 安卓
window.DAppPlayExtend && window.DAppPlayExtend.sendApiRequest(JSON.stringify(params))
// iOS
window.webkit && window.webkit.messageHandlers && window.webkit.messageHandlers.sendApiRequest.postMessage(JSON.stringify(params))
```

## native app回传给封装的js的方式
```
    // 执行window对象上的executeCallback方法，将处理的结果传入函数
    window.executeCallback = (result) => {
       if (typeof result == 'string') {
           result = JSON.parse(result)
       }
       lockMap[result.id].release()
       resultMap[result.id] = result.payload
       // 销毁锁对象
       delete lockMap[result.id]
   }
   // result的格式
   result = {
        id: xxx,
        payload: {} // 字符串或者boolean或者map
   }
```

## 方法说明
* getIdentity
> 返回身份信息
```
接到的值格式：
{
    id: xxxx,  // 唯一随机ID
    type: 'getOrRequestIdentity', // 类型
    // 载荷
    payload: {
        fields: requiredFields
    }
}
// requiredFields是一个对象
const requiredFields = {
    personal: ['firstname', 'lastname', 'email', 'birthdate'], // 可选
    location: ['phone', 'address', 'city', 'state', 'country', 'zipcode'], // 可选
    // 可选
    accounts: [
        {
            blockchain:'eos',
            host:'127.0.0.1',
            port:8888,
            chainId:'038f4b0fc8ff18a4f0842a8f0564611f6e96e8535901dd45e43ac8691a1c4dca'
        }
    ]
}
// 返回的值格式：
{
    // 可选
    personal:{
        firstname:'Clark',
        lastname:'Kent',
        email:'superheroes@anonymous.com',
        birthdate:'29-3-1938'
    },
    // 可选
    location:{
        phone:'555-5555',
        address:'1938 Sullivan Lane',
        city:'Nowhere',
        state:'OK',
        country:{ code:'US', name:'United States' },
        zipcode:'73038'
    },
    // 可选
    accounts:[
        {
            blockchain:'eos',
            name:'testaccount',
            authority:'active',
            publicKey:'EOS6cMkDMRPKgDdDhCjmzxy1spk6CKJp2kcpFcHdL4vQFwMRXrJbM'
        }
    ],
    hash: "209fc3ed71c85e55bb9af14258856d66699d5e26ab487e022c61312bb94efd2e",
    kys: false,
    name: "ding",
    publicKey: "EOS6cMkDMRPKgDdDhCjmzxy1spk6CKJp2kcpFcHdL4vQFwMRXrJbM"
}
```
* getIdentityFromPermissions
> 从权限组中返回身份
```
接到的值格式：
{
    id: xxxx,  // 唯一随机ID
    type: 'identityFromPermissions', // 类型
    payload: {} // 载荷
}
返回的值格式：
{
    // 可选
    personal:{
        firstname:'Clark',
        lastname:'Kent',
        email:'superheroes@anonymous.com',
        birthdate:'29-3-1938'
    },
    // 可选
    location:{
        phone:'555-5555',
        address:'1938 Sullivan Lane',
        city:'Nowhere',
        state:'OK',
        country:{ code:'US', name:'United States' },
        zipcode:'73038'
    },
    // 可选
    accounts:[
        {
            blockchain:'eos',
            name:'testaccount',
            authority:'active',
            publicKey:'EOS6MRyAjQq...'
        }
    ],
    hash: "209fc3ed71c85e55bb9af14258856d66699d5e26ab487e022c61312bb94efd2e",
    kys: false,
    name: "ding",
    publicKey: "EOS6cMkDMRPKgDdDhCjmzxy1spk6CKJp2kcpFcHdL4vQFwMRXrJbM"
}
```
* forgetIdentity
> 忘记身份
```
// 接到的值格式
{
    id: xxx,
    type: 'forgetIdentity',
    payload: {}
}
// 返回值格式
{
    id: xxx,
    payload: boolean // true或者false
}
```
* getArbitrarySignature
> 对任意属性签名
```$xslt
// 接到的值格式
{
    id: xxx,
    type: 'requestArbitrarySignature',
    payload: {
        publicKey: 'EOS6cMkDMRPKgDdDhCjmzxy1spk6CKJp2kcpFcHdL4vQFwMRXrJbM',
        data: '90b1ca6cba845dcb40860829a594524a102700000000000004454f530000000006e8bdace8b4a6',
        whatfor: 'xxx',
        isHash: boolean // true或false
    }
}
// 返回值格式
{
    id: xxx,
    // 签名结果
    payload: 'SIG_K1_KdX9RvAEwPyrtUht2bHjwo5BeCEVgSAwXxfDMoQuqyHD4hexd35RVdkYYBWUbfJcLMmuMZx4a7rLfRbd6ZAwBQyeYmUGKZ'
}
```
* suggestNetwork
> 请求添加网络
```$xslt
// 接收值的格式
{
    id: xxx,
    type: 'requestAddNetwork',
    payload: {
        network: {}
    }
}
// 返回值格式
{
    id: xxx,
    payload: boolean // true或者false
}
```
* requestSignature
> 请求签名(转账示例)
```$xslt
// 接收值的格式
{
    id: xxx,
    type: 'requestSignature',
    payload: {
        buf: {
            data: Array(153),
            type: 'Buffer'
        },
        messages: [
            {
                authorization: [{ actor: 'thisdingtest', permission: 'actvie' }]
            }
        ],
        network: {
            blockchain: 'eos',
            chainId: '038f4b0fc8ff18a4f0842a8f0564611f6e96e8535901dd45e43ac8691a1c4dca',
            host: 'jungle.cryptolions.io',
            name: '',
            port: 18888,
            protocol: 'http'
        },
        requiredFields: {
            accounts: [],
            location: [],
            personal: []
        },
        transaction: {
            actions: [
                {
                    account: 'eosio.toke',
                    authorization: [{ actor: 'thisdingtest', permission: 'active' }],
                    data: '90b1ca6cba845dcb40860829a594524a102700000000000004454f530000000006e8bdace8b4a6',
                    name: 'transfer'
                }
            ],
            context_free_actions: [],
            delay_sec: 0,
            expiration: '2018-09-04T06:08:01',
            max_cpu_usage_ms: 0,
            net_usage_words: 0,
            ref_block_num: 15345,
            ref_block_prefix: 1414019985,
            transaction_extensions: []
        }
    }
}
// 返回值格式
{
    signatures: ['SIG_K1_KmKHgTpLuPNc7L6S7NkaJSyNknUoWuzi4VCKcuyCj1WWCMH2cMtqURaJG8LdeyHk8xSs3nUkGWT6WM4f3NXRjvvurKPPqw'],
    returnedFields:{}
}
```
* createTransaction (几乎用不到)
> 创建交易
```$xslt
// 接收值格式
{
    id: xxx,
    type: 'createTransaction',
    payload: {
        blockchain,
        actions,
        account,
        network
    }
}
// 返回值格式
```
* authenticate (几乎用不到)
> 鉴权
```
// 接到的值格式
{
    id: xxx,
    type: 'authenticate',
    payload: {}
}
// 返回值格式
{
    id: xxx,
    payload: {}
}
```
* getPublicKey (几乎用不到)
> 获取公钥
```$xslt
// 接到的值格式
{
    id: xxx,
    type: 'getPublicKey',
    payload: {
        blockchain: 'xxx'
    }
}
// 返回值格式
```
* linkAccount (几乎用不到)
> 连接账号
```$xslt
// 接收值的格式
{
    id: xxx,
    type: 'linkAccount',
    payload: {
        publicKey: 'xxx',
        account: 'xxx',
        network: {}
    }
}
// 返回值格式
```
* getVersion (几乎用不到)
> 返回版本信息
```
// 接到的值格式
{
    id: xxxx,  // 唯一随机ID
    type: 'getVersion', // 类型
    payload: {} // 载荷
}
// 返回的值格式：
{
    id: xxx,
    payload: "8.4.0" // 版本号
}
```
* requireVersion (几乎用不到)
> 旧版本中的方法（三方应用会请求版本号）