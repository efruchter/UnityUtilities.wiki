Point Model Forward Toward Target
========================
    var v3T = target - model.position;
    var stepSize = Time.deltaTime * 10;
    model.forward = Vector3.Slerp(model.forward, v3T, stepSize);