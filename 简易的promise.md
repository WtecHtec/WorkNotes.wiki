	const PENDING = 'pending'
			const RESOLVED = 'resoved'
			const REJECTED = 'rejected'
			
			function  MyPromise(fn) {
				const that = this 
				
				// 状态
				that.state = PENDING
				
				
			    that.value = null
				
				// resolve 回调函数 
				that.resolvedCallbacks = []
				// reject 回答函数
				that.rejectCallbacks = []
				// resolve 函数
				function resolve(value) {
					if(that.state === PENDING) {
						that.state = RESOLVED
						that.value = value
						that.resolvedCallbacks.map(cb=> cb(that.value))
					}
				}
				
				// rejected 函数
				function rejected(value) {
					if(that.state === PENDING){
						that.state = REJECTED
						that.value = value
						that.rejectCallbacks.map(cb=>cb(that.value))
					}
				}
				
				
				// 执行
				try {
					console.log(fn)
					fn(resolve,rejected)
				}catch(err){
					rejected(err)
				}
				
				
			}
			MyPromise.prototype.then = function(onFulfiled,onRejected){
				const that = this
				
				onFulfiled = typeof onFulfiled === 'function'?onFulfiled:(v)=> v
				
				onRejected = typeof onRejected === 'function'?onRejected:(r)=>{ throw r}
				
				if(that.state === PENDING) {
					that.resolvedCallbacks.push(onFulfiled)
					that.rejectCallbacks.push(onRejected)
				}	
				if(that.state === RESOLVED) {
					onFulfiled(that.value)
				}
				
				if(that.state === REJECTED) {
					onRejected(that.value)
				}
				
			}
			
			new MyPromise((resolve,reject)=>{
				setTimeout(()=>{
					resolve(1)
				},0)
			}).then(v=>{
				console.log(v)
			})