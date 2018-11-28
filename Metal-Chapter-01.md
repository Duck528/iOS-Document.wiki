```swift
import PlaygroundSupport
import MetalKit

// iOS Simulator의 경우 지원되지 않기 때문에 아래 코드에서 오류가 발생
guard let device = MTLCreateSystemDefaultDevice() else {
    fatalError("GPU is not supported")
}

// MTKView는 (MacOS: NSView, iOS: UIView)의 하위 클래스
let frame = CGRect(x: 0, y: 0, width: 600, height: 600)
let view = MTKView(frame: frame, device: device)
view.clearColor = MTLClearColor(red: 1, green: 1, blue: 0.8, alpha: 1)

// Allocator는 Mesh Data의 메모리 관리를 한다
let allocator = MTKMeshBufferAllocator(device: device)
let mdlMesh = MDLMesh(
    sphereWithExtent: [0.2, 0.75, 0.2],
    segments: [100, 100],
    inwardNormals: false,
    geometryType: .triangles,
    allocator: allocator)
let mesh = try MTKMesh(mesh: mdlMesh, device: device)

guard let commandQueue = device.makeCommandQueue() else {
    fatalError("Could not create command queue")
}

// Shader는 GPU에서 동작하는 작은 프로그램이다
let shader = """
#include <metal_stdlib>
using namespace metal;
struct VertexIn {
float4 position [[ attribute(0) ]];
};
vertex float4 vertex_main(const VertexIn vertex_in [[ stage_in ]]) {
return vertex_in.position;
}
fragment float4 fragment_main() {
return float4(0, 0.4, 0.21, 1);
}
"""
// vertex_main: vertex 위치를 조정
// fragment_main: pixel 컬러를 조정

let library = try device.makeLibrary(source: shader, options: nil)
let vertexFunction = library.makeFunction(name: "vertex_main")
let fragmentFunction = library.makeFunction(name: "fragment_main")

let descriptor = MTLRenderPipelineDescriptor()
descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm
descriptor.vertexFunction = vertexFunction
descriptor.fragmentFunction = fragmentFunction
descriptor.vertexDescriptor = MTKMetalVertexDescriptorFromModelIO(mesh.vertexDescriptor)

let pipelineState = try device.makeRenderPipelineState(descriptor: descriptor)

guard
    let commandBuffer = commandQueue.makeCommandBuffer(),
    let descriptor = view.currentRenderPassDescriptor,
    let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: descriptor) else {
        fatalError()
}

// commandBuffer: GPU에서 동작할 모든 명령어가 저장 됨
// renderEncoder: GPU로 보내기 위한 모든 정보가 저장되어 있어 GPU가 Vertexs를 그릴 수 있도록 함

renderEncoder.setRenderPipelineState(pipelineState)
renderEncoder.setVertexBuffer(mesh.vertexBuffers[0].buffer, offset: 0, index: 0)

guard let submesh = mesh.submeshes.first else {
    fatalError()
}

renderEncoder.drawIndexedPrimitives(
    type: .triangle,
    indexCount: submesh.indexCount,
    indexType: submesh.indexType,
    indexBuffer: submesh.indexBuffer.buffer,
    indexBufferOffset: 0)

// RenderEncoder에게 더 이상 draw가 호출되지 않음을 알림
renderEncoder.endEncoding()

// MTKView는 CoreAnimation의 지원을 받음 (CAMetalLayer)
// CAMetalLayer는 Metal이 읽고 쓸 수 있는 Drawable Texture를 가짐
guard let drawable = view.currentDrawable else {
    fatalError()
}

commandBuffer.present(drawable)
commandBuffer.commit()

PlaygroundPage.current.needsIndefiniteExecution = true
PlaygroundPage.current.liveView = view

```