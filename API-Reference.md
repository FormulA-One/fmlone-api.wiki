
<h4>
<a id="user-content-2api-reference" class="anchor" href="#2api-reference" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2、API Reference</h4>
<table>
<thead>
<tr>
<th>接口</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2mcreateorder">POST /api_v2/mCreateOrder</a></td>
<td>创建委托</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2mcancelorder">POST /api_v2/mCancelOrder</a></td>
<td>撤销一个订单</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2morderdetail">POST /api_v2/mCancelOrderAll</a></td>
<td>撤销当前委托订单</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2morderdetail">POST /api_v2/mOrderDetail</a></td>
<td>查询一个订单详情</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2morderlist">POST /api_v2/mOrderList</a></td>
<td>查询当前委托</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2morderdetail">POST /api_v2/mAssets</a></td>
<td>查询当前用户的所有账户</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#post-api_v2morderdetail">POST /api_v2/mAsset</a></td>
<td>查询指定账户的余额</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2mquotation">GET /api_v2/mQuotation</a></td>
<td>查询牌价</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2mdepth">GET /api_v2/mDepth</a></td>
<td>查询深度</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2morderbook">GET /api_v2/mOrderBook</a></td>
<td>查询交易历史</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2mquotationall">GET /api_v2/mAllQuotation</a></td>
<td>查询所有牌价</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2mkline">GET /api_v2/mKline</a></td>
<td>查询K线</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2mcoin">GET /api_v2/mCoin</a></td>
<td>查询币</td>
</tr>
<tr>
<td><a href="https://github.com/FormulA-One/fmlone-api/wiki/API-Reference#get-api_v2mpair">GET /api_v2/mPair</a></td>
<td>查询交易对</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-创建委托" class="anchor" href="#%E5%88%9B%E5%BB%BA%E5%A7%94%E6%89%98" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>创建委托</h4>
<h4>
<a id="user-content-post-api_v2mcreateorder" class="anchor" href="#post-api_v2mcreateorder" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mCreateOrder</h4>
<p>请求参数</p>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
<td></td>
</tr>
<tr>
<td>order_amount</td>
<td>true</td>
<td>string</td>
<td>委托量</td>
<td>根据交易对amount_decimal设定</td>
</tr>
<tr>
<td>price</td>
<td>true</td>
<td>string</td>
<td>下单价格</td>
<td>根据交易对price_decimal设定</td>
</tr>
<tr>
<td>type</td>
<td>true</td>
<td>string</td>
<td>下单类型</td>
<td>1:买入，2：卖出</td>
</tr>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
<td></td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>随机字符串</td>
<td>16位字符串</td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
<td>大写</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AE" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>status</td>
<td>true</td>
<td>string</td>
<td>状态：1，正常；-1错误</td>
</tr>
<tr>
<td>msg</td>
<td>true</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>data</td>
<td>true</td>
<td>object</td>
<td>返回数据</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mCreateOrder 
    {
        "api_key": "379167147529601024",
        "nonce_str": "PxSDlTI8lPp8HP6y",
        "order_amount": "121212.000000",
        "pair_id": "29",
        "price": "0.200000",
        "type": "1",
        "sign": "E5E08F3002525DA839979CD619FF2B08DDDBEC591C4162F8F10CCB25D55EA1A7"
    }
Reponse:
    {
        "status": 1,
        "msg": "order_success",
        "data": {
            "order_no": "380552280325226496"
        }
    }
</code></pre>
<h4>
<a id="user-content-撤销单个订单-api" class="anchor" href="#%E6%92%A4%E9%94%80%E5%8D%95%E4%B8%AA%E8%AE%A2%E5%8D%95-api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>撤销单个订单 API</h4>
<h5>
<a id="user-content-post-api_v2mcancelorder" class="anchor" href="#post-api_v2mcancelorder" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mCancelOrder</h5>
<h5>
<a id="user-content-请求参数" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
<td></td>
</tr>
<tr>
<td>order_no</td>
<td>true</td>
<td>string</td>
<td>订单编号</td>
<td></td>
</tr>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
<td></td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>随机字符串</td>
<td>16位字符串</td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
<td>大写</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据-1" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AE-1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>status</td>
<td>true</td>
<td>string</td>
<td>状态：1，正常；-1错误</td>
</tr>
<tr>
<td>msg</td>
<td>true</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>data</td>
<td>true</td>
<td>object</td>
<td>返回数据</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-1" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mCancelOrder 
    {
        "api_key": "379167147529601024",
        "nonce_str": "7FdcmsIbvRtLJ5xN",
        "order_no": "380552280325226496",
        "pair_id": "29",
        "sign": "18E0B2015B90AD7B24120F4F6626AFA04810F796C4DCE7202E4DAA692A9F04A7"
    }
Reponse:
    {
        "status": '1',
        "msg": "cancel_order_success",
        "data": []
    }
</code></pre>
<h4>
<a id="user-content-撤销所有订单--api" class="anchor" href="#%E6%92%A4%E9%94%80%E6%89%80%E6%9C%89%E8%AE%A2%E5%8D%95--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>撤销所有订单  API</h4>
<h5>
<a id="user-content-post-api_v2mcancelorderall" class="anchor" href="#post-api_v2mcancelorderall" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mCancelOrderAll</h5>
<h5>
<a id="user-content-请求参数-1" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
<td></td>
</tr>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
<td></td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>随机字符串</td>
<td>16位字符串</td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
<td>大写</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据-2" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AE-2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>status</td>
<td>true</td>
<td>string</td>
<td>状态：1，正常；-1错误</td>
</tr>
<tr>
<td>msg</td>
<td>true</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>data</td>
<td>true</td>
<td>object</td>
<td>返回数据</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-2" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mCancelOrderAll
    {
        "api_key": "379167147529601024",
        "nonce_str": "7FdcmsIbvRtLJ5xN",
        "pair_id": "29",
        "sign": "18E0B2015B90AD7B24120F4F6626AFA04810F796C4DCE7202E4DAA692A9F04A7"
    }
Reponse:
    {
        "status": '1',
        "msg": "cancel_order_success",
        "data": []
    }
</code></pre>
<h4>
<a id="user-content-查看订单--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E8%AE%A2%E5%8D%95--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看订单  API</h4>
<h5>
<a id="user-content-post-api_v2morderdetail" class="anchor" href="#post-api_v2morderdetail" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mOrderDetail</h5>
<h5>
<a id="user-content-请求参数-2" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
<td></td>
</tr>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
<td></td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>随机字符串</td>
<td>16位字符串</td>
</tr>
<tr>
<td>order_no</td>
<td>true</td>
<td>string</td>
<td>订单编号</td>
<td></td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
<td>大写</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>order_no</td>
<td>true</td>
<td>string</td>
<td>订单编号</td>
</tr>
<tr>
<td>order_amount</td>
<td>true</td>
<td>string</td>
<td>委托量</td>
</tr>
<tr>
<td>created_at</td>
<td>true</td>
<td>string</td>
<td>订单创建时间戳</td>
</tr>
<tr>
<td>type</td>
<td>true</td>
<td>string</td>
<td>订单类型（1:买，2:卖）</td>
</tr>
<tr>
<td>price</td>
<td>true</td>
<td>string</td>
<td>委托价</td>
</tr>
<tr>
<td>deal_amount</td>
<td>true</td>
<td>string</td>
<td>已成交量</td>
</tr>
<tr>
<td>fee</td>
<td>true</td>
<td>string</td>
<td>手续费</td>
</tr>
<tr>
<td>status</td>
<td>true</td>
<td>string</td>
<td>订单状态（1:委托中，2：已成交，3:部分成交，4：已撤销）</td>
</tr>
<tr>
<td>updated_at</td>
<td>true</td>
<td>string</td>
<td>订单更新时间</td>
</tr>
<tr>
<td>fee_coin_code</td>
<td>true</td>
<td>string</td>
<td>手续费币码</td>
</tr>
<tr>
<td>argv_price</td>
<td>true</td>
<td>string</td>
<td>成交均价</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-3" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-3" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mOrderDetail
    {
        "api_key": "379167147529601024",
        "nonce_str": "sLmFWZulvFx0PDdq",
        "order_no": "379555178895900672",
        "pair_id": "29",
        "sign": "411F25C87CDA9A87FDD0FD806845DA3FE0951AF4C58A481052F1DD203A4E3F5B"
    }
Reponse:
    {
        "status": 1,
        "msg": "",
        "data": {
            "order_no": "379555178895900672",
            "order_amount": "121212.00000000",
            "created_at": "1542099406",
            "type": "1",
            "price": "0.20000000",
            "deal_amount": "0.00000000",
            "fee": "0.00000000",
            "status": "4",
            "updated_at": "1542288810",
            "fee_coin_code": "INC",
            "argv_price": "0.00000000",
        }
    }
</code></pre>
<h4>
<a id="user-content-查看委托中订单列表--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E5%A7%94%E6%89%98%E4%B8%AD%E8%AE%A2%E5%8D%95%E5%88%97%E8%A1%A8--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看委托中订单列表  API</h4>
<h5>
<a id="user-content-post-api_v2morderlist" class="anchor" href="#post-api_v2morderlist" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mOrderList</h5>
<h5>
<a id="user-content-请求参数-3" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-3" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>16位随机字符串</td>
</tr>
<tr>
<td>status</td>
<td>true</td>
<td>int</td>
<td>状态ID</td>
</tr>
<tr>
<td>page</td>
<td>true</td>
<td>string</td>
<td>分页页码</td>
</tr>
<tr>
<td>limit</td>
<td>true</td>
<td>string</td>
<td>每页条数，最大100</td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分二维数组" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86%E4%BA%8C%E7%BB%B4%E6%95%B0%E7%BB%84" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分，二维数组）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>order_no</td>
<td>true</td>
<td>string</td>
<td>订单编号</td>
</tr>
<tr>
<td>order_amount</td>
<td>true</td>
<td>string</td>
<td>委托量</td>
</tr>
<tr>
<td>created_at</td>
<td>true</td>
<td>string</td>
<td>订单创建时间戳</td>
</tr>
<tr>
<td>type</td>
<td>true</td>
<td>string</td>
<td>订单类型（1:买，2:卖）</td>
</tr>
<tr>
<td>price</td>
<td>true</td>
<td>string</td>
<td>委托价</td>
</tr>
<tr>
<td>deal_amount</td>
<td>true</td>
<td>string</td>
<td>已成交量</td>
</tr>
<tr>
<td>fee</td>
<td>true</td>
<td>string</td>
<td>手续费</td>
</tr>
<tr>
<td>status</td>
<td>true</td>
<td>string</td>
<td>订单状态（1:委托中，2：已成交，3:部分成交，4：已撤销）</td>
</tr>
<tr>
<td>updated_at</td>
<td>true</td>
<td>string</td>
<td>订单更新时间</td>
</tr>
<tr>
<td>fee_coin_code</td>
<td>true</td>
<td>string</td>
<td>手续费币码</td>
</tr>
<tr>
<td>argv_price</td>
<td>true</td>
<td>string</td>
<td>成交均价</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-4" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-4" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mOrderList
    {
        "api_key": "379167147529601024",
        "limit": "2",
        "nonce_str": "FlWA72Cls4qkZx6Y",
        "status": 1, // 委托单状态，1:委托中，2:已成交，3:部分成交，4:已撤销
        "page": "1",
        "pair_id": "29",
        "sign": "7F74B661E2AB03D7A3D5F2A0927F201D8E1B09F5DD9CC33540E38BBD96E36D53"
    }
Reponse:
    {
        "status": "1",
        "msg": "成功",
        "data": [{
            "order_no": "380555744115687424",
            "order_amount": "121212.00000000",
            "created_at": "1542337959",
            "type": "1",
            "price": "0.20000000",
            "deal_amount": "0.00000000",
            "fee": "0.00000000",
            "status": "1",
            "updated_at": "1542337959",
            "fee_coin_code": "INC",
            "argv_price": "0.00000000"
        }, {
            "order_no": "379555186181406720",
            "order_amount": "121212.00000000",
            "created_at": "1542099408",
            "type": "1",
            "price": "0.20000000",
            "deal_amount": "0.00000000",
            "fee": "0.00000000",
            "status": "1",
            "updated_at": "1542099408",
            "fee_coin_code": "INC",
            "argv_price": "0.00000000"
        }]
    }
</code></pre>
<h4>
<a id="user-content-查看单个资产--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E5%8D%95%E4%B8%AA%E8%B5%84%E4%BA%A7--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看单个资产  API</h4>
<h5>
<a id="user-content-post-api_v2masset" class="anchor" href="#post-api_v2masset" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mAsset</h5>
<h5>
<a id="user-content-请求参数-4" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-4" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>coin_id</td>
<td>true</td>
<td>string</td>
<td>币ID</td>
</tr>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>16位随机字符串</td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-1" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>available_amount</td>
<td>true</td>
<td>string</td>
<td>可用资产</td>
</tr>
<tr>
<td>frozen_amount</td>
<td>true</td>
<td>string</td>
<td>冻结资产</td>
</tr>
<tr>
<td>lock_amount</td>
<td>true</td>
<td>string</td>
<td>锁仓</td>
</tr>
<tr>
<td>coin_id</td>
<td>true</td>
<td>string</td>
<td>币ID</td>
</tr>
<tr>
<td>amount</td>
<td>true</td>
<td>string</td>
<td>总资产</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-5" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-5" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mAsset
    {
        "api_key": "379167147529601024",
        "coin_id": "1",
        "nonce_str": "SxapeBjRLynquQui",
        "sign": "87C4642B8AF9F25A538732BCD9833F939DB49D0999A3AB636113AED8761B2B97"
    }
Reponse:
    {
        "status": "1",
        "msg": "",
        "data": {
            "available_amount": "997983.72597702",
            "frozen_amount": "0.00000000",
            "lock_amount": "0.00000000",
            "coin_id": "1",
            "amount": "997983.72597702"
        }
    }
</code></pre>
<h4>
<a id="user-content-查看所有资产--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E6%89%80%E6%9C%89%E8%B5%84%E4%BA%A7--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看所有资产  API</h4>
<h5>
<a id="user-content-post-api_v2massets" class="anchor" href="#post-api_v2massets" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api_v2/mAssets</h5>
<h5>
<a id="user-content-请求参数-5" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-5" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>api_key</td>
<td>true</td>
<td>string</td>
<td>应用ID</td>
</tr>
<tr>
<td>nonce_str</td>
<td>true</td>
<td>string(16)</td>
<td>16位随机字符串</td>
</tr>
<tr>
<td>sign</td>
<td>true</td>
<td>string</td>
<td>签名</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分二维数组-1" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86%E4%BA%8C%E7%BB%B4%E6%95%B0%E7%BB%84-1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分,二维数组）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>available_amount</td>
<td>true</td>
<td>string</td>
<td>可用资产</td>
</tr>
<tr>
<td>frozen_amount</td>
<td>true</td>
<td>string</td>
<td>冻结资产</td>
</tr>
<tr>
<td>lock_amount</td>
<td>true</td>
<td>string</td>
<td>锁仓</td>
</tr>
<tr>
<td>coin_id</td>
<td>true</td>
<td>string</td>
<td>币ID</td>
</tr>
<tr>
<td>amount</td>
<td>true</td>
<td>string</td>
<td>总资产</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-6" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-6" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Request:
    POST /api_v2/mAssets
    {
        "api_key": "379167147529601024",
        "nonce_str": "SxapeBjRLynquQui",
        "sign": "87C4642B8AF9F25A538732BCD9833F939DB49D0999A3AB636113AED8761B2B97"
    }
Reponse:
    {
        "status": "1",
        "msg": "",
        "data": [{
            "coin_id": "1",
            "available_amount": "997983.72597702",
            "frozen_amount": "0.00000000",
            "lock_amount": "0.00000000",
            "amount": "997973.72597702"
        }, {
            "coin_id": "12",
            "available_amount": "563246.28219274",
            "frozen_amount": "436363.00000000",
            "lock_amount": "0.00000000",
            "amount": "999609.28219274"
        }, {
            "coin_id": "3",
            "available_amount": "1.53400000",
            "frozen_amount": "0.0000000",
            "lock_amount": "0.00000000",
            "amount": "1.53400000"
        }]
    }
</code></pre>
<h4>
<a id="user-content-查看牌价--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E7%89%8C%E4%BB%B7--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看牌价  API</h4>
<h5>
<a id="user-content-get-api_v2mquotation" class="anchor" href="#get-api_v2mquotation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mQuotation</h5>
<h5>
<a id="user-content-请求参数-6" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-6" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-2" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
<tr>
<td>created_at</td>
<td>true</td>
<td>string</td>
<td>时间戳</td>
</tr>
<tr>
<td>last_price</td>
<td>true</td>
<td>string</td>
<td>最新成交价</td>
</tr>
<tr>
<td>high</td>
<td>true</td>
<td>string</td>
<td>24小时最高成交价</td>
</tr>
<tr>
<td>low</td>
<td>true</td>
<td>string</td>
<td>24小时最低成交价</td>
</tr>
<tr>
<td>pair_name</td>
<td>true</td>
<td>string</td>
<td>交易对名字</td>
</tr>
<tr>
<td>volume</td>
<td>true</td>
<td>string</td>
<td>24小时成交量</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-7" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-7" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data": {
                "id": "3",
                "created_at": "1526470078",
                "last_price": "2.6857",
                "high": "2.6858",
                "low": "2.6857",
                "pair_name": "ETH_INC",
                "volume": "201.00000000"
        }
    }
</code></pre>
<h4>
<a id="user-content-查看深度--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E6%B7%B1%E5%BA%A6--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看深度  API</h4>
<h5>
<a id="user-content-get-api_v2mdepth" class="anchor" href="#get-api_v2mdepth" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mDepth</h5>
<h5>
<a id="user-content-请求参数-7" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-7" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分二维数组-2" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86%E4%BA%8C%E7%BB%B4%E6%95%B0%E7%BB%84-2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分,二维数组）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>price</td>
<td>true</td>
<td>string</td>
<td>委托价</td>
</tr>
<tr>
<td>volume</td>
<td>true</td>
<td>string</td>
<td>数量(非累加)</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-8" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-8" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
                "price": "0.01400000",
                "amount": "10242.6474"
            },
            {
                "price": "0.01356200",
                "amount": "2356"
            }]
    }
</code></pre>
<h4>
<a id="user-content-查看所有牌照--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E6%89%80%E6%9C%89%E7%89%8C%E7%85%A7--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看所有牌照  API</h4>
<h5>
<a id="user-content-get-api_v2mquotationall" class="anchor" href="#get-api_v2mquotationall" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mQuotationAll</h5>
<h5>
<a id="user-content-请求参数-8" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-8" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-3" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-3" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
<tr>
<td>created_at</td>
<td>true</td>
<td>string</td>
<td>时间戳</td>
</tr>
<tr>
<td>last_price</td>
<td>true</td>
<td>string</td>
<td>最新成交价</td>
</tr>
<tr>
<td>high</td>
<td>true</td>
<td>string</td>
<td>24小时最高成交价</td>
</tr>
<tr>
<td>low</td>
<td>true</td>
<td>string</td>
<td>24小时最低成交价</td>
</tr>
<tr>
<td>pair_name</td>
<td>true</td>
<td>string</td>
<td>交易对名字</td>
</tr>
<tr>
<td>volume</td>
<td>true</td>
<td>string</td>
<td>24小时成交量</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-9" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-9" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "pair_name": "MANA_BTC",
            "id": "33",
            "created_at": "1542168103",
            "last_price": "0.00001432",
            "high": "1.54E-5",
            "low": "0.00001430",
            "volume": "2522094.40050000"
        },
        {
            "pair_name": "MANA_ETH",
            "id": "32",
            "created_at": "1542168069",
            "last_price": "0.00047837",
            "high": "0.00052",
            "low": "0.000473",
            "volume": "2137502.73550000"
        }]
    }
</code></pre>
<h4>
<a id="user-content-查看交易历史--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E4%BA%A4%E6%98%93%E5%8E%86%E5%8F%B2--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看交易历史  API</h4>
<h5>
<a id="user-content-get-api_v2morderbook" class="anchor" href="#get-api_v2morderbook" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mOrderBook</h5>
<h5>
<a id="user-content-请求参数-9" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-9" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-4" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-4" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>true</td>
<td>string</td>
<td>交易方向(1:买入，2:卖出)</td>
</tr>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
<tr>
<td>price</td>
<td>true</td>
<td>string</td>
<td>成交价格</td>
</tr>
<tr>
<td>volume</td>
<td>true</td>
<td>string</td>
<td>成交量</td>
</tr>
<tr>
<td>turnover</td>
<td>true</td>
<td>string</td>
<td>成交额</td>
</tr>
<tr>
<td>created_at</td>
<td>true</td>
<td>string</td>
<td>创建时间戳</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-10" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-10" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "type": "1",
            "pair_id": "28",
            "price": "1.00000000",
            "volume": "2",
            "turnover": "2",
            "created_at": "1542357731"
        },
        {
            "type": "1",
            "pair_id": "28",
            "price": "1.00000000",
            "volume": "1",
            "turnover": "1",
            "created_at": "1542357601"
        }]
    }
</code></pre>
<h4>
<a id="user-content-查看k线--api" class="anchor" href="#%E6%9F%A5%E7%9C%8Bk%E7%BA%BF--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看K线  API</h4>
<h5>
<a id="user-content-get-api_v2mkline" class="anchor" href="#get-api_v2mkline" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mKline</h5>
<h5>
<a id="user-content-请求参数-10" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-10" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>pair_id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
<tr>
<td>time</td>
<td>true</td>
<td>string</td>
<td>时间段1m, 5m, 15m, 30m; 1h, 2h, 4h, 6h, 12h; 1d, 7d (m 代表分钟; h 代表小时; d 代表天)</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-5" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-5" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>last_price</td>
<td>true</td>
<td>string</td>
<td>最新价格</td>
</tr>
<tr>
<td>open_price</td>
<td>true</td>
<td>string</td>
<td>开盘价格</td>
</tr>
<tr>
<td>low</td>
<td>true</td>
<td>string</td>
<td>最低成交价</td>
</tr>
<tr>
<td>high</td>
<td>true</td>
<td>string</td>
<td>最高成交价</td>
</tr>
<tr>
<td>volume</td>
<td>true</td>
<td>string</td>
<td>24小时成交量</td>
</tr>
<tr>
<td>start_time</td>
<td>true</td>
<td>string</td>
<td>开始时间</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-11" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-11" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "last_price": "0.01461489",
            "open_price": "0.01461489",
            "low": "0.01461489",
            "high": "0.01461489",
            "volume": "6052",
            "start_time": "1542609000"
        },
        {
            "last_price": "0.01456317",
            "open_price": "0.01524813",
            "low": "0.01456317",
            "high": "0.01524813",
            "volume": "16490.00000000",
            "start_time": "1542608700"
        }]
    }
</code></pre>
<h4>
<a id="user-content-查看所有币种--api" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E6%89%80%E6%9C%89%E5%B8%81%E7%A7%8D--api" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看所有币种  API</h4>
<h5>
<a id="user-content-get-api_v2mcoin" class="anchor" href="#get-api_v2mcoin" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mCoin</h5>
<h5>
<a id="user-content-请求参数-11" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-11" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-6" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-6" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>coin_id</td>
<td>true</td>
<td>string</td>
<td>币ID</td>
</tr>
<tr>
<td>coin_code</td>
<td>true</td>
<td>string</td>
<td>币名称</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-12" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-12" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre><code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "coin_id": "18",
            "coin_code": "MANA",
            "status": "1"
        },
        {
            "coin_id": "17",
            "coin_code": "GXC",
            "status": "1"
        }]
    }
</code></pre>
<h4>
<a id="user-content-查看所有币种--api-1" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E6%89%80%E6%9C%89%E5%B8%81%E7%A7%8D--api-1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看所有币种  API</h4>
<h5>
<a id="user-content-get-api_v2mpair" class="anchor" href="#get-api_v2mpair" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api_v2/mPair</h5>
<h5>
<a id="user-content-请求参数-12" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%8F%82%E6%95%B0-12" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求参数</h5>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-响应数据data部分-7" class="anchor" href="#%E5%93%8D%E5%BA%94%E6%95%B0%E6%8D%AEdata%E9%83%A8%E5%88%86-7" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>响应数据（data部分）:</h4>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>数据类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>true</td>
<td>string</td>
<td>交易对ID</td>
</tr>
<tr>
<td>pair_name</td>
<td>true</td>
<td>string</td>
<td>交易对名</td>
</tr>
<tr>
<td>is_trade</td>
<td>true</td>
<td>string</td>
<td>是否可以交易</td>
</tr>
<tr>
<td>price_decimal</td>
<td>true</td>
<td>string</td>
<td>价格小数位</td>
</tr>
<tr>
<td>amount_decimal</td>
<td>true</td>
<td>string</td>
<td>数量小数位</td>
</tr>
<tr>
<td>status</td>
<td>true</td>
<td>string</td>
<td>状态</td>
</tr>
</tbody>
</table>
<h4>
<a id="user-content-请求响应例子-13" class="anchor" href="#%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E4%BE%8B%E5%AD%90-13" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>请求响应例子:</h4>
<pre>
<code>Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "id": "33",
            "pair_name": "MANA_BTC",
            "is_trade": "1",
            "price_decimal": "8",
            "amount_decimal": "4",
            "status": "2"
        },
        {
            "id": "32",
            "pair_name": "MANA_ETH",
            "is_trade": "1",
            "price_decimal": "8",
            "amount_decimal": "4",
            "status": "2"
        }]
    }
</code>
</pre>
